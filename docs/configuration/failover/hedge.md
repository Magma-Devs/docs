---
title: "Hedge"
description: "Send a slow request to a second provider in parallel and use the first good response."
---

# Hedge

If a relay has not returned by a fixed deadline, Smart Router sends the **same request** to a second node in parallel. The first response wins, and the slower attempt is discarded.

## What it solves

Hedging reduces tail latency. With hedging off, a node that is slower than its 99th-percentile, but has not timed out yet, slows down every request that waits on it. With hedging on, the fastest of N parallel attempts cuts off the slow node's tail.

## How it triggers

A ticker in the relay state machine triggers hedges. On each tick, if no response has arrived and an attempt slot is free, the router sends a new attempt. Later ticks keep sending parallel attempts, up to the retry cap.

![Hedge timeline: attempt 1 to Provider 1 is slow, so after the tick a hedge sends the same request to Provider 2, which answers first and wins, and Provider 1's late answer is thrown away](../../assets/diagrams/hedge.svg)

Hedging uses the same mechanism as retry. The only difference is *why* the next attempt is sent:

| Trigger | What it's called |
|---|---|
| Previous attempt errored | retry |
| Previous attempt is taking too long | hedge |

Both share the attempt counter and the 10-attempt ceiling. Error retries also stop when errors exceed `--set-relay-retry-limit` (default 3); ticker hedges skip that error-limit check.

A read's [deciding attempt](backup.md#the-deciding-attempt), its one attempt past those limits, is never hedged: once it goes out, no other attempt does.

## When hedges win

| Scenario | Hedge helps? |
|---|---|
| One slow node, others fast | yes; the hedge skips the slow one |
| All nodes slow | no; the fastest is still slow |
| One unresponsive node | yes, but [retry](retry.md) also does this once the node errors |
| Tail latency on indexer-style heavy reads | yes; p99 improves significantly |
| Write traffic (`sendRawTransaction`) | covered by **stateful fan-out** instead. Methods marked stateful in the spec are sent once, in parallel, to up to 10 eligible primaries. Under the `cost` strategy, or with a node pin, a write goes to one node. Backups get every write with `--stateful-to-backup`. Otherwise a write reaches them only when no primary of its route can take it: every primary is blocked or out of rotation, or no primary serves the route at all |
| JSON-RPC batch requests | no; batches are not hedged by default, because a batch can carry a write. See [Batch requests](retry.md#batch-requests) |

## When to be cautious

- **Cost**: every hedge sends a real upstream request. If you run high traffic and cost matters, compare the gain from hedging with your per-call upstream price.
- **Idempotency**: methods marked stateful in the spec are never hedged. The router also treats the common transaction-submission methods, such as `eth_sendRawTransaction`, as stateful whatever the spec says. Any other state-changing method that the spec does not mark stateful can still be hedged; check its spec.
- **Node rate limits**: hedging multiplies your request rate against each node. Make sure your selection policy spreads attempts across the pool.

## Configuration

The hedge interval is the per-attempt window: a method-specific `timeout_ms`, or CU × 100ms floored by `--min-relay-timeout` (default 1s), plus two block times for hanging methods. The `router-relay-timeout` header overrides it. There is no global disable-hedging flag. A header window at or above the request budget, or a strict node pin, prevents hedging for that request. The global floor is capped to half the processing timeout if set at or above it. See [Timeout](timeout.md) and [Retry](retry.md).

## Observability

| Metric | Meaning |
|---|---|
| `smartrouter_hedge_total` | requests that hedged, counted once per request |
| `smartrouter_hedge_success_total` / `smartrouter_hedge_failed_total` | hedged requests that succeeded / failed |
| `smartrouter_hedge_attempts` | histogram of hedge relays per request (buckets 1…10) |
| Tracing | each hedged attempt is a parallel span under the same parent |

On the response, a hedge sets `router-hedge-triggered: true`, and the attempt that lost the race still counts in `Router-Retries` and is named in `Router-Provider-Address`, even though the router cancelled it once the winner answered. See [Response headers](../../api/directives.md#response-headers).

See the [Metrics reference](../../reference/metrics.md#hedging) for labels and types.
