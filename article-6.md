# What WebAssembly Actually Costs in Production: A Rust Function in Node.js, Measured

The usual pitch for WebAssembly on the server is "write the hot path in Rust, get native speed." The pitch leaves out the bill: a module has to be read, compiled, and instantiated before its first call, it owns a block of memory that never shrinks, and every string you pass in is copied across a boundary. This article moves one function from JavaScript to Rust-compiled wasm and measures each of those costs.

**All figures are local measurements (本地实测).** Hardware and software: AMD Ryzen 7 5700G (8 cores / 16 threads), 32 GB RAM, Windows 11 host running Ubuntu 24.04 under WSL2 (kernel 6.18, 15 GB assigned to the VM), Node.js 24.23.0, rustc 1.100.1. Cold-start numbers are medians of 50 fresh processes after 3 discarded warm-up runs; throughput numbers are the median of three benchmark runs. A WSL2 VM on a desktop is noisier than a quiet server, so read the ratios, not the last digit. I did not measure an edge runtime; the edge section lists what changes there.

## The function

Levenshtein distance is a fair test: pure CPU, two strings in, one integer out. The Rust version has no dependencies and no `wasm-bindgen`, so nothing hides in generated glue:

```rust
// src/lib.rs
use std::alloc::{alloc as sys_alloc, dealloc as sys_dealloc, Layout};

pub fn distance(a: &[u8], b: &[u8]) -> u32 {
    if a.is_empty() {
        return b.len() as u32;
    }
    let mut prev: Vec<u32> = (0..=b.len() as u32).collect();
    let mut cur = vec![0u32; b.len() + 1];
    for (i, &ca) in a.iter().enumerate() {
        cur[0] = i as u32 + 1;
        for (j, &cb) in b.iter().enumerate() {
            let cost = if ca == cb { 0 } else { 1 };
            cur[j + 1] = (prev[j] + cost).min(prev[j + 1] + 1).min(cur[j] + 1);
        }
        std::mem::swap(&mut prev, &mut cur);
    }
    prev[b.len()]
}

#[no_mangle]
pub extern "C" fn alloc(len: usize) -> *mut u8 {
    unsafe { sys_alloc(Layout::from_size_align(len.max(1), 1).unwrap()) }
}

#[no_mangle]
pub unsafe extern "C" fn dealloc(ptr: *mut u8, len: usize) {
    sys_dealloc(ptr, Layout::from_size_align(len.max(1), 1).unwrap())
}

#[no_mangle]
pub unsafe extern "C" fn levenshtein(a: *const u8, a_len: usize, b: *const u8, b_len: usize) -> u32 {
    distance(
        std::slice::from_raw_parts(a, a_len),
        std::slice::from_raw_parts(b, b_len),
    )
}
```

```toml
# Cargo.toml
[package]
name = "editdist"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[profile.release]
opt-level = 3

[profile.small]
inherits = "release"
opt-level = "z"
lto = true
codegen-units = 1
panic = "abort"
strip = true
```

```bash
rustup target add wasm32-unknown-unknown
cargo build --release --target wasm32-unknown-unknown
cargo build --profile small --target wasm32-unknown-unknown
```

The module exports `alloc` and `dealloc` because wasm functions only take numbers. A string must be written into the module's linear memory first.

## The loader, with the copy in plain sight

```js
// wasm.js
import { readFile } from 'node:fs/promises';

const encoder = new TextEncoder();

export async function load(path) {
  const bytes = await readFile(path);
  const module = await WebAssembly.compile(bytes);
  const { exports } = await WebAssembly.instantiate(module, {});

  function put(str) {
    const max = str.length * 3; // worst case for UTF-8
    const ptr = exports.alloc(max);
    // Re-create the view every call: memory.buffer is replaced when memory grows.
    const view = new Uint8Array(exports.memory.buffer, ptr, max);
    const { written } = encoder.encodeInto(str, view);
    return [ptr, written, max];
  }

  function levenshtein(a, b) {
    const [pa, la, ca] = put(a);
    const [pb, lb, cb] = put(b);
    try {
      return exports.levenshtein(pa, la, pb, lb);
    } finally {
      exports.dealloc(pa, ca);
      exports.dealloc(pb, cb);
    }
  }
  return { levenshtein, exports };
}
```

One call is two allocations, two UTF-8 encodes, the real work, and two frees. `wasm-bindgen` generates much the same for a `&str` argument; writing it by hand makes the cost visible.

The JavaScript baseline is the same two-row algorithm over `Uint32Array` rows with `charCodeAt` and explicit comparisons. It is one implementation; a different function will give a different ratio.

## Cost 1: cold start

Each sample is a fresh `node` process that loads the implementation, computes `levenshtein('kitten', 'sitting')`, and reports timings from `performance.now()`, which in Node counts from process start.

| Cold start, median of 50 processes | JS (before) | wasm (after) |
|---|---|---|
| Load the implementation | 2.0 ms | 10.7 ms |
| — read `.wasm` from disk | – | 2.6 ms |
| — `WebAssembly.compile` | – | 1.07 ms |
| — `WebAssembly.instantiate` | – | 0.19 ms |
| First call | 0.18 ms | 0.93 ms |
| Process start to first result | 53.7 ms | 57.0 ms |
| Process wall time (spawn to exit) | 79.4 ms | 79.9 ms |

Two things stand out. First, compile plus instantiate is 1.3 ms for this 21.8 KB module, small next to the roughly 50 ms Node spends booting (an empty script reached user code at 49.7 ms). Second, more than half of the 10.7 ms is not WebAssembly at all. It is the loader: importing `node:fs/promises`, creating a `TextEncoder`, and awaiting three promises. Measure the glue as well as the module.

The caveat is size. This module has no dependencies, and compile time grows with code size. I did not measure a multi-megabyte module, so I give no per-megabyte figure; run the same test on your own artifact.

## Cost 2: memory

| Memory after first call, median of 50 processes | JS (before) | wasm (after) |
|---|---|---|
| RSS | 46 MB | 49 MB |
| V8 `heapUsed` | 4.16 MB | 4.49 MB |
| wasm linear memory | – | 1,088 KB |

The module starts with 17 pages (64 KB each) of linear memory before doing anything, because the Rust toolchain reserves a 1 MB stack by default. After the full benchmark, which compares 1,024-byte strings, linear memory was 1,152 KB: it grew by one page and stayed there. Linear memory can grow and cannot shrink, so one request with a 50 MB input sets the memory floor for the life of the instance. Cap input size before the boundary or recycle the instance.

## Cost 3: the boundary

Steady state, after warm-up, in nanoseconds per call:

| Input length (bytes each) | JS (before) | wasm (after) | wasm / JS |
|---|---|---|---|
| 8 | 681 ns | 854 ns | 1.25× slower |
| 64 | 42.2 µs | 9.3 µs | 4.5× faster |
| 1,024 | 10.4 ms | 1.88 ms | 5.5× faster |

For 8-byte strings the wasm version loses. The work is 64 cell updates, and two allocations plus two encodes cost more than that. By 64 bytes the copy is noise and Rust is 4.5 times faster. The crossover depends on your function, but the shape is general: wasm pays a fixed toll per call, so it wins on heavy calls and loses on chatty ones. If your hot path is a million tiny calls, batch them into one call over a packed buffer.

## Cost 4: the "optimize for size" trap

Since cold start depends on module size, the common advice is `opt-level = "z"` with LTO. Here is what that bought on this module:

| Build profile | `release` (before) | `small` (after) |
|---|---|---|
| `.wasm` size | 21,843 bytes | 20,431 bytes |
| gzip size | 8,417 bytes | 8,572 bytes |
| `WebAssembly.compile` | 1.07 ms | 0.96 ms |
| 64-byte call | 9.3 µs | 22.0 µs |
| 1,024-byte call | 1.88 ms | 3.94 ms |

It saved 6% on disk, got slightly larger after gzip, saved a tenth of a millisecond once at startup, and made every call more than twice as slow, because `z` stops the compiler from unrolling and vectorizing the inner loop. On a module this small it is a bad trade. On a multi-megabyte module the size win may be real, so measure both ends.

## What changes at the edge

I ran none of this on an edge platform, so this is a list of things to verify, not results.

- **Loading differs.** Cloudflare Workers does not compile wasm from bytes at request time. You import the `.wasm` file as a module, so the read and compile rows leave your request path and bundle size limits take their place.
- **Cold starts are more frequent.** An isolate platform starts instances far more often than a Node server that boots once, so instantiate and first-call costs recur.
- **Memory is a hard limit.** Isolates have a fixed ceiling, so grow-and-never-shrink turns from a cost into a crash.

## Three common mistakes

**1. Benchmarking only the warm loop.** The warm numbers above say "5× faster." The cold table says the first call is 5× slower and loading costs 8.7 ms more. Both are true. Which one matters depends on whether you run a long-lived server or a short-lived function.

**2. Caching a view of `memory.buffer`.** When linear memory grows, the old `ArrayBuffer` is detached and every `Uint8Array` built on it becomes zero-length. Writes into it fail silently, and the bug only appears on the first input large enough to trigger a grow. Create the view after `alloc`, every time, as the loader above does.

**3. Assuming a smaller build is a faster build.** `opt-level = "z"` halved throughput here to save 1.4 KB. Check size, compile time, and per-call time together before changing a profile.

## Checklist

- [ ] Cold start measured in fresh processes, not inside one warmed-up process
- [ ] Glue code (file read, imports, encoder setup) timed separately from compile and instantiate
- [ ] Per-call cost measured at your real input sizes, including the smallest
- [ ] Chatty call patterns batched into one call over a packed buffer
- [ ] Input size capped before the boundary, since linear memory never shrinks
- [ ] Views over `memory.buffer` re-created after any call that can allocate
- [ ] `release` and size-optimized profiles compared on size, compile time, and throughput
- [ ] Hardware, runtime version, and run count recorded next to every number you publish
