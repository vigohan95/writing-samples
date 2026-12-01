# Kafka Exactly-Once in Practice: Idempotent Producers, Transactions, and the Three Places It Breaks

"Exactly-once" in Kafka is a narrow promise. For a consume-transform-produce loop inside one cluster, the output records and the input offset commit either all happen or none do. This article builds that loop in Node.js, kills it mid-transaction, and checks the result from outside. Then it covers three places where the guarantee quietly stops applying: rebalances, the boundary of a transaction, and the consumer's isolation level.

I ran everything on a single-node `apache/kafka:3.9.1` broker (KRaft) with `@confluentinc/kafka-javascript` 1.11.0 (librdkafka 2.16.0) on Node.js 24.23.0. Timings are local measurements (本地实测) on an AMD Ryzen 7 5700G with 32 GB RAM, under WSL2 Ubuntu 24.04. The counts are exact; the timings will differ on your hardware.

## Two mechanisms, two different jobs

An **idempotent producer** gets a producer id from the broker and numbers each batch per partition. When the client retries after a timeout, the broker sees a sequence number it already has and drops the copy. That removes retry duplicates inside one producer session. It does nothing when your process crashes and reprocesses input after a restart.

A **transaction** covers that case. A producer with a `transactionalId` can write to several partitions and add the consumer's offsets to the same atomic unit. The id also identifies the producer across restarts: when a new process registers the same id, the broker rejects the old one and aborts whatever it left open.

## Setup

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:3.9.1
mkdir eos-demo && cd eos-demo && npm init -y
npm install @confluentinc/kafka-javascript@1.11.0
```

```js
// common.js
const { Kafka } = require('@confluentinc/kafka-javascript').KafkaJS;

const run = process.env.RUN ?? 'a'; // suffix so each experiment gets fresh topics
module.exports = {
  kafka: new Kafka({ kafkaJS: { brokers: ['localhost:9092'], logLevel: 1 } }),
  topics: { orders: `orders-${run}`, payments: `payments-${run}`, audit: `audit-${run}` },
  groupId: `order-processor-${run}`,
};
```

`seed.js` creates three topics with three partitions each and writes the input with an idempotent producer:

```js
// seed.js
const { kafka, topics } = require('./common');

(async () => {
  const count = Number(process.argv[2] ?? 300);
  const admin = kafka.admin();
  await admin.connect();
  await admin.createTopics({
    topics: Object.values(topics).map(topic => ({ topic, numPartitions: 3 })),
  });
  await admin.disconnect();

  // idempotent: retries inside the client cannot create duplicates or reorder a partition
  const producer = kafka.producer({ kafkaJS: { idempotent: true, acks: -1 } });
  await producer.connect();
  const messages = [];
  for (let i = 1; i <= count; i++) {
    messages.push({ key: `order-${i}`, value: JSON.stringify({ id: i, amount: 10 + (i % 7) }) });
  }
  await producer.send({ topic: topics.orders, messages });
  await producer.disconnect();
  console.log(`seeded ${count} orders into ${topics.orders}`);
})();
```

## The transactional processor

Each order becomes one record in `payments` and one in `audit`. Both writes and the offset commit go into one transaction.

```js
// processor.js
const { kafka, topics, groupId } = require('./common');

const instance = process.argv[2] ?? 'p1';
const crashAfter = Number(process.env.CRASH_AFTER ?? 0);
const log = (...a) => console.log(new Date().toISOString(), instance, ...a);

(async () => {
  const consumer = kafka.consumer({
    kafkaJS: { groupId, fromBeginning: true, autoCommit: false }, // offsets go through the producer
  });
  const producer = kafka.producer({
    kafkaJS: { transactionalId: `order-processor-${instance}`, acks: -1 }, // implies idempotent
  });
  await producer.connect(); // registers the id, fences older instances, aborts their open transaction
  await consumer.connect();
  await consumer.subscribe({ topics: [topics.orders] });

  let committed = 0;
  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      const order = JSON.parse(message.value.toString());
      const tx = await producer.transaction();
      try {
        await tx.send({
          topic: topics.payments,
          messages: [{ key: message.key, value: JSON.stringify({ orderId: order.id, charged: order.amount }) }],
        });
        await tx.send({
          topic: topics.audit,
          messages: [{ key: message.key, value: JSON.stringify({ orderId: order.id, by: instance }) }],
        });
        if (crashAfter && committed === crashAfter) {
          await producer.flush({ timeout: 5000 }); // make sure the records reached the broker
          log(`crashing inside transaction for order ${order.id}`);
          process.kill(process.pid, 'SIGKILL');
        }
        await tx.sendOffsets({
          consumer, // passes group metadata, so a stale group member is rejected
          topics: [{ topic, partitions: [{ partition, offset: String(Number(message.offset) + 1) }] }],
        });
        await tx.commit();
        if (++committed % 50 === 0) log(`committed ${committed}`);
      } catch (err) {
        log('transaction failed:', err.message);
        await tx.abort();
        consumer.seek({ topic, partition, offset: message.offset }); // process this message again
      }
    },
  });

  process.on('SIGTERM', async () => {
    await consumer.disconnect();
    await producer.disconnect();
    process.exit(0);
  });
})();
```

Three details carry the guarantee. `autoCommit: false` stops the consumer committing offsets on its own schedule. `sendOffsets` puts the offset commit inside the transaction, with the next offset to read, not the one just processed. On failure the code aborts and seeks back, so the message is processed again.

`CRASH_AFTER` is the test hook: after that many commits, the process flushes two records to the broker and kills itself before committing.

## A verifier that does not trust the processor

```js
// verify.js
const { kafka, topics } = require('./common');

(async () => {
  const readUncommitted = process.argv[2] === 'uncommitted';
  const consumer = kafka.consumer({
    kafkaJS: { groupId: `verify-${Date.now()}`, fromBeginning: true, readUncommitted },
  });
  await consumer.connect();
  await consumer.subscribe({ topics: [topics.payments, topics.audit] });

  const seen = { [topics.payments]: [], [topics.audit]: [] };
  let last = Date.now();
  await consumer.run({
    eachMessage: async ({ topic, message }) => {
      seen[topic].push(JSON.parse(message.value.toString()).orderId);
      last = Date.now();
    },
  });
  while (Date.now() - last < 4000) await new Promise(r => setTimeout(r, 200)); // idle = caught up
  await consumer.disconnect();

  const out = { isolation: readUncommitted ? 'read_uncommitted' : 'read_committed' };
  for (const [topic, ids] of Object.entries(seen)) {
    out[topic] = { total: ids.length, distinct: new Set(ids).size };
  }
  console.log(JSON.stringify(out));
})();
```

## Experiment A: crash, then restart with the same id

```bash
export RUN=a
node seed.js 300
CRASH_AFTER=100 node processor.js p1     # dies inside transaction 101
node verify.js uncommitted
node verify.js committed
```

```text
p1 committed 100
p1 crashing inside transaction for order 29
{"isolation":"read_uncommitted","payments-a":{"total":101,"distinct":101},"audit-a":{"total":101,"distinct":101}}
{"isolation":"read_committed","payments-a":{"total":100,"distinct":100},"audit-a":{"total":100,"distinct":100}}
```

The half-finished transaction is physically in both topics; only a `read_committed` consumer is protected from it. Restart `node processor.js p1`, let it finish, and verify again:

```text
{"isolation":"read_committed","payments-a":{"total":300,"distinct":300},"audit-a":{"total":300,"distinct":300}}
{"isolation":"read_uncommitted","payments-a":{"total":301,"distinct":300},"audit-a":{"total":301,"distinct":300}}
```

300 inputs, 300 outputs per topic, no duplicates. The aborted record is still on disk, and the uncommitted reader sees that order twice.

With one message per transaction the processor committed about 45 transactions per second here. Production code should put a whole batch in one transaction.

## Pitfall 1: rebalances

**The dead member keeps its partitions for a while.** After `kill -9`, the restarted processor did not commit anything for about 30 seconds after the crash. The group coordinator waits for the session timeout before it gives the dead member's partitions away. Exactly-once says nothing about latency; tune `sessionTimeout` to the pause you can accept.

**A replacement with a new `transactionalId` cannot clean up.** Experiment B repeats the crash, then starts `node processor.js p2`, which registers `order-processor-p2`:

| Time after crash | What a `read_committed` verifier saw |
|---|---|
| +7 s to +30 s | 100 of 300 (p2 waiting for the rebalance) |
| +32 s | p2 has committed the remaining 200 |
| +37 s to +59 s | 202 of 300 |
| +70 s | 300 of 300 |

For almost 40 seconds, 98 committed records were invisible. p1's transaction was still open on one partition, and a `read_committed` consumer cannot read past the first open transaction in a partition. Nothing could abort it except the broker's `transaction.timeout.ms` (60 s by default) expiring. In Experiment A the restarted `p1` reused its id, so registering it aborted the leftover at once.

The rule: a `transactionalId` must be stable across restarts of the same logical instance, such as a StatefulSet ordinal, never a random UUID. Keep `transactionTimeout` close to your real processing time as the fallback.

**Offsets need the consumer's group metadata.** `sendOffsets({ consumer, ... })` sends the member's generation with the offsets, so an instance that lost its partitions mid-work has its commit rejected instead of overwriting the new owner's progress. Older examples pass only a group id string; this client requires the consumer object.

## Pitfall 2: what a transaction can and cannot span

Writes to `payments`, `audit`, and the offsets topic committed together, and the two output topics never disagreed: 100 and 100, then 300 and 300. Several topics in one transaction is the normal case.

The boundary is the cluster. A transaction cannot include:

- **A second Kafka cluster.** Mirrored or bridged topics are outside it.
- **A database write or an HTTP call.** If the handler charges a card and the transaction then aborts, the message is processed again and the card is charged twice. Side effects need an idempotency key on the other system, or an outbox table.

Transactions also depend on the internal `__transaction_state` topic, which defaults to replication factor 3 and `min.isr` 2. On a one-broker dev cluster a transactional producer cannot initialize unless both are 1. The `apache/kafka` image sets `transaction.state.log.replication.factor=1` and `transaction.state.log.min.isr=1`, which is why the demo works; a hand-written `server.properties` often lacks them.

## Pitfall 3: the consumer's isolation level

A transactional producer cannot protect a consumer that reads everything. Experiment A showed it: 301 records for 300 orders under `read_uncommitted`.

Defaults differ between clients. This JavaScript client defaults to `readUncommitted: false`. The Java consumer defaults to `isolation.level=read_uncommitted`, so a Spring Boot service downstream needs `spring.kafka.consumer.isolation-level=read_committed` set explicitly. Check every consumer of a transactional topic, including connectors owned by other teams.

`read_committed` has a cost, measured in Pitfall 1: one stuck producer delays every downstream reader of that partition.

## Three common mistakes

**1. Treating `idempotent: true` as exactly-once.** It removes retry duplicates within one producer session. After a crash, the consumer re-reads from the last committed offset and the producer writes the results again.

**2. Committing offsets through the consumer.** With `autoCommit` left on, or a manual `commitOffsets` after `tx.commit()`, the offset and the output are two separate writes. A crash between them gives you a duplicate or a lost message, depending on the order.

**3. Generating a fresh `transactionalId` per process.** It works in every happy-path test. After the first hard crash, the old transaction blocks `read_committed` readers until it times out, which was about 70 seconds here with default settings.

## Checklist

- [ ] Producer has a `transactionalId` that survives restarts of the same instance
- [ ] Consumer auto-commit is off; offsets go through `sendOffsets` with the consumer object
- [ ] Committed offset is last processed offset + 1
- [ ] On an abortable error: abort, seek back, retry; on a fatal error: exit and restart
- [ ] Every downstream consumer sets `read_committed` explicitly
- [ ] `transaction.timeout.ms` is close to real processing time
- [ ] `__transaction_state` replication settings match the broker count
- [ ] Side effects outside Kafka are idempotent or go through an outbox
- [ ] A kill-and-verify test like Experiment A runs against a real broker
