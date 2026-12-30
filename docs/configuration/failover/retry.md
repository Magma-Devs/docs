---
title: "Retry"
description: "Retry failed responses automatically on a different provider."
---

# Retry

When an upstream returns a **retryable** error, Smart Router tries the request again on a different node.

For the next attempt, the pool holds only nodes that have not already failed for this relay. The [RPC Node selection](../projects/selection-policies.md) policy picks the next candidate from it.

## What's retryable

The error classifier ([`protocol/common/error_classifier.go`](https://github.com/Magma-Devs/smart-router/blob/main/protocol/common/error_classifier.go)) gives every failure a coded classification, and each code carries a **retryable** flag ([`protocol/common/error_codes.go`](https://github.com/Magma-Devs/smart-router/blob/main/protocol/common/error_codes.go)). This flag is the main signal. A non-retryable classification stops retries at once for *every* terminal error: connection failures, malformed requests and chain-level rejections alike.

| Layer | Examples | Behaviour |
|---|---|---|
| **`PROTOCOL_*`** (connection / session) | network timeout, connection reset, node unavailable | transport and consistency errors retry on another node; the rest are terminal |
| **`NODE_*`** (node response) | 5xx upstream, rate limited, node syncing, data not held (a REST 404) → retryable; a node's own refusal (method not found, unimplemented, endpoint not found, access denied) → retried on another node without blaming the node; request exceeds node limit → terminal | per-code |
| **`CHAIN_*`** (execution / state) | `eth_call` reverted, out of gas, nonce too low → terminal; block/tx not found, state pruned → retryable | per-code |
| **`USER_*`** (bad request) | malformed JSON, invalid params, invalid address | always terminal; charges normal CU |

The full code tables and per-code retryability are in [Error codes](../../reference/error-codes.md).

A retry re-sends the **same request** to a different node. It does not change what the request asks for. No extension such as `archive` is added on retry, so the retry pool is the same pool the first attempt used, minus the nodes that already failed. Each request starts with its own retry budget. Nothing is remembered between requests.

The router decides archive routing once, before the first attempt, from the block the request names. If the router cannot read the block from a request, it does not route that request to archive automatically. This covers methods that name a block or transaction by hash (such as `eth_getTransactionReceipt` or `debug_traceTransaction`), and [EIP-1898](https://eips.ethereum.org/EIPS/eip-1898) block objects that name the block by hash, `{"blockHash": …}`. The router reads a `{"blockNumber": …}` block object like a plain block number. This is by design: the router does not look up the height behind a hash, and a retry does not add `archive` either, even when the first node answers that it no longer holds the data: it goes to the same pool as the first attempt. To read old data by hash, send the request with the [`router-extension: archive`](../../api/directives.md#override-the-extension) directive.

## Limits

| Limit | Value | Notes |
|---|---|---|
| Error-retry limit | `--set-relay-retry-limit` (default `3`) | Errors tolerated before the relay gives up. `0` turns retries off, except for a read's deciding attempt (below). This is the setting you tune. It also bounds a new subscription's failover: at most this many more upstreams after the first. An upstream whose connection pool in the router has no room is passed without using up a retry. |
| Hard attempt ceiling | `10` | Hardcoded constant `MaximumNumberOfTickerRelayRetries`. It is an upper bound on *total* attempts, including ticker-driven [hedges](hedge.md), except a read's deciding attempt (below). It is separate from the error-retry limit and is not available as a flag. |
| Overall budget | `--default-processing-timeout` (default `30s`) | Ends retries even if attempts remain. |
| Per-attempt window | `--min-relay-timeout` floor, or `router-relay-timeout` header | When the window passes, the next node is tried in parallel, and the attempt in flight keeps running. See [Timeout](timeout.md). |

The cap you control is `--set-relay-retry-limit`. The error-retry path stops when errors exceed
that limit: with limit L, the (L+1)th error stops error retries. With the default 3, that is the first attempt plus up to three retries, subject to the pool and overall budget. Hedges can still add attempts. The hardcoded `10` is only the ceiling that the
ticker/hedge path can reach. Most relays stop much sooner.

A read goes one attempt past these limits when every error it got is a fault that counts only once another node answers, such as a JSON-RPC `-32603` error object or a REST redirect the router does not follow. Where a limit would stop it, it makes one [deciding attempt](backup.md#the-deciding-attempt) instead, to a backup first, if a node it has not asked could take it. This holds at `--set-relay-retry-limit 0` too. Up to v1.8.0 such a read stopped at the limit.

## Turning retries down or off

Retries are on by default and tolerate `--set-relay-retry-limit` errors (default 3). To change this, set the flag:

- `--set-relay-retry-limit 0` - **disable retries**. The first error is returned immediately. A read whose first error is a fault that counts only once another node answers, such as a `-32603` error object, is the exception: it can still make its [deciding attempt](backup.md#the-deciding-attempt). A new WebSocket or gRPC subscription then asks one upstream. It passes over only upstreams whose connection pool in the router has no room ([details](backup.md#websocket-and-grpc-subscriptions)).
- `--set-relay-retry-limit 5` - tolerate more errors before giving up.

This is a global startup flag, not a per-relay control. No per-request header turns off retry for a single call.

## Batch requests

**By default, a JSON-RPC batch request gets no automatic retry and no failover.** If the node that received the batch returns an error, that result goes back to the client. The router does not resend the batch to another node, either as a retry or as a [hedge](hedge.md).

This is on purpose. A batch can include a write, such as `eth_sendRawTransaction`, next to reads. Resending the batch would resend the write. To retry a failed batch, have the client resend only the sub-requests that are safe to repeat.

There is one exception. If every attempt so far failed only because the node was rate-limited (`429`), nothing ran. The batch then moves to another node like any other rate-limited request.

Three startup flags control batch handling:

| Flag | Default | Effect |
|---|---|---|
| `--disable-batch-request-retry` | `true` | Batches get no retry or failover. Set it to `false` to retry batches like single requests. Only do this if your clients never put writes in a batch. |
| `--batch-node-error-on-any` | `true` (`false` up to v1.8.0) | Decides when a batch response counts as a node error. By default, a batch is an error if **any** sub-request failed, and its worst failed sub-request decides how it counts. Set it to `false` to count a batch as an error only if **no** sub-request succeeded, so one success hides failed sub-requests. A batch that holds a write counts as an error only if every sub-request failed, under either value. From v1.8.1, either way, a batch with a failed sub-request is never cached and carries `router-identified-node-error: true` (one exception: see [Batches](../../interfaces/jsonrpc.md#batches)). |
| `--max-batch-request-size` | `0` (unlimited) | Largest batch accepted. A larger batch is refused before it reaches a node (see [Requests the router answers itself](../../interfaces/jsonrpc.md#requests-the-router-answers-itself)). The router's log names the error [`PROTOCOL_BATCH_SIZE_EXCEEDED`](../../reference/error-codes.md) (`1022`), and the reply does not carry it. |

With the default `--disable-batch-request-retry true`, `--batch-node-error-on-any` does not change whether a batch is retried. It still decides whether the batch response counts as a node error.

## When retries don't help

Some failures look retryable on the wire but do not recover when the router switches nodes. For example:

- A bad request (malformed JSON, invalid params), which is always terminal.
- A consensus-level error returned by every healthy node (the chain itself rejected it).

The classifier handles these cases without using up the budget.

A method that none of your nodes supports is different. A node's refusal (method not found, unimplemented, endpoint not found, access denied) is that node's claim about itself, so the router asks another node. When every node refuses, the request uses its retry budget and the caller gets the first refusal. If a node returns a non-retryable error instead, such as a revert, the caller gets that error. The refusing nodes are not blamed. A refusal of a method the chain spec does not list at all stays final. See [Error codes](../../reference/error-codes.md#retry-cu-and-caching).

## Rate-limited upstreams

A `429` is retryable, but the node that returned it is treated differently from a node
that failed. The relay moves to another node, as with any other retryable error. A
rate-limited node is healthy but busy, so the attempt counts as neither a failure nor a
success (no availability or latency sample). The node is also **held off**: selection
skips it for the rest of this relay, and for later relays, until the hold-off expires.

- **How long.** If the upstream sent `Retry-After`, the hold-off is at least that long
  (capped at 1h). Otherwise it starts at 30s and doubles on each consecutive `429` from
  the same URL, capped at 30m. Up to 20% jitter is added so a fleet held off by the same
  vendor does not come back in one burst.
- **A burst counts once** (from v1.8.1). A `429` that arrives while the node or its whole provider is
  already held off, such as the reply to a request that was already in flight, adds no
  strike and does not restart or extend the hold-off. Only a longer `Retry-After` moves
  it: the node stays held off at least that long. Such a `429` is counted as `suppressed`
  (see [Observability](#observability)).
- **Account-wide caps.** When two different URLs of the same provider are held off at
  once, the whole provider is held off on every chain. A vendor cap is usually
  per-account, and per-URL hold-offs alone would keep overloading the account through
  its other chains.
- **Any answer clears it.** Once the node answers a request, with a success or a real
  error, its hold-off and strike count are cleared.
- **You still get an answer.** If every candidate is held off, the router uses the one
  whose hold-off expires soonest. A hold-off never makes the router answer with its own
  `429`, and the router never writes its own `Retry-After`: a node's answer that goes
  back to the client carries the node's own `Retry-After` as it came, never the hold-off
  the router computed. The router's own `429` comes only when every node it asked was
  rate limiting and none sent an answer it can pass on (JSON-RPC and Tendermint RPC,
  from v1.8.1).
  A `router-select-provider` pin and existing sticky
  sessions bypass the hold-off, because an explicit request takes priority.

The same hold-off also covers spec re-verification, recovery probes and WebSocket
subscriptions, so a rate-limited node is not re-probed on a fixed schedule either.

## Pinning to one node

The `router-select-provider` header is strict by default: the selected node's answer, including an error, returns without retries or hedges. Set `router-select-provider-allow-retry: true` to allow another node after failure. Sticky sessions remain strict. See [Directives](../../api/directives.md).

## Observability

| Metric | Meaning |
|---|---|
| `smartrouter_retries_total` | retry attempts triggered (beyond the first try) |
| `smartrouter_retries_success_total` / `smartrouter_retries_failed_total` | retried requests that succeeded / failed |
| `smartrouter_retry_attempts` | histogram of attempts per retried request (buckets 1…10) |
| `smartrouter_rate_limit_holdoffs_total` | hold-off events by `provider` and `event` (`recorded` / `escalated` / `cleared`, and from v1.8.1 `suppressed`). This is the signal that an upstream is rate-limiting you |
| `smartrouter_rate_limit_holdoff_seconds` | histogram of applied hold-off durations, per `provider` |
| Tracing | each retry attempt is a span; use the trace ID in the response headers to correlate them |

See the [Metrics reference](../../reference/metrics.md#retries) for labels and types, and
[Rate-limit hold-off](../../reference/metrics.md#rate-limit-hold-off) for the hold-off pair.
