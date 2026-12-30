---
title: "Timeout"
description: "Set the overall request budget and the per-attempt window that starts another node attempt."
---

# Timeout

Two timeouts apply to every relay: an **overall budget** for the whole request, and a **per-attempt window** that sets when the next node is tried. Hedging and retries run inside the budget.

## The two timeouts

| Timeout | Default | Set by |
|---|---|---|
| Overall (whole relay) | `30s` | `--default-processing-timeout` CLI flag |
| Per-attempt window | `1s` floor | `--min-relay-timeout` CLI flag, or `router-relay-timeout` header |

If both are set:

- The **overall** timeout caps the whole relay, including all retries and hedges. When it fires, the client gets the most useful result available (the best partial response, or a timeout error). It is never shorter than the per-attempt window.
- The **per-attempt window** is how long a node is expected to take. When it passes with no answer, Smart Router sends the same request to another node. This is a [hedge](hedge.md). The first attempt is **not** cancelled. It keeps running, and whichever attempt answers first wins. The window is the more important setting for tuning tail latency.

A method's window is its compute units × `100ms`, raised to the `--min-relay-timeout` floor. With the `1s` floor, `eth_blockNumber` (10 CU) gets `1s` and `eth_call` (20 CU) gets `2s`. A method whose chain spec sets its own timeout uses that timeout instead, and a hanging call adds twice the chain's block time.

The [Helm chart](../../deployment/kubernetes.md#the-helm-chart) sets the floor to `10s`, so on a chart install a method up to 100 CU gets a `10s` window, unless its chain spec sets its own timeout or it is a hanging call.

## What happens when the window passes

The window starts the next attempt. It does not end the current one. An attempt ends only when the request ends: a node answers, the [retry policy](retry.md) stops, or the overall budget runs out. A read's [deciding attempt](backup.md#the-deciding-attempt) is the exception: if it has not answered one window after it went out, the read answers the caller without it, and the attempt runs on to its own budget.

A method that is slower than its window still succeeds, as long as it answers within the overall budget. Until September 2026, the window also cancelled the attempt. A method slower than the window could then fail on every node, even with most of the budget unused. That no longer happens.

A node that has still not answered when the overall budget runs out counts as unresponsive and loses score. A node that was cancelled because another node answered first is not penalized.

A write works differently, because it goes to every selected node at once and is never sent again. Each node's copy of a write has a budget of its own: the write's window, at least `60s`, and never more than the overall budget. On a gRPC node, the copy's `grpc-timeout` is that budget. A copy still unanswered when its budget runs out ends there, and its node counts as unresponsive and loses score, as above. The write is reported as unknown, never as refused, because that node may have received it. A node that accepts a write within its copy's budget still wins. One that would accept later is reported as unknown. A chain whose writes need longer than `60s` gets the extra time from its window, which comes from the method's timeout in the chain's spec. Up to v1.8.0, every copy of a write ran until the overall budget ran out, which is `180s` for a write by default.

If a write (for example `eth_sendRawTransaction`) ends before any node answers, the reply says the transaction's status is unknown, not that it failed. On JSON-RPC and Tendermint RPC it is HTTP 200 with the router's error `-32096` and `Router-Write-Outcome: unknown`; on REST it is HTTP 500 with the router's error `OUTCOME_UNKNOWN` and `Router-Write-Outcome: unknown` (routers up to v1.8.0 answered `transaction status unclear`). Either way the reply carries `Router-Tx-Hash` when the router knows the transaction's hash. The write may already have been broadcast, so check on-chain before you resubmit it. See [what the caller gets](backup.md#what-the-caller-gets-when-neither-tier-can-serve) and [On REST](backup.md#on-rest).

## The header override

Clients can override the per-attempt timeout for a specific request:

```
router-relay-timeout: 12s
```

Format: any Go duration (`500ms`, `5s`, `1m30s`). The router limits the override:

| Header value | Per-attempt timeout used |
|---|---|
| zero, negative, or not a duration | ignored; the server-derived default applies |
| under `300ms` | `300ms` (*not* the `--min-relay-timeout` floor, so a client can still go below that floor) |
| `300ms` up to the request's own budget | the value as sent |
| above the request's own budget | the request's own budget, or up to `--max-caller-relay-timeout` if the operator set it higher |

The request's own budget is the overall timeout it gets with no header. It is `--default-processing-timeout`, doubled for methods of 50 CU or more, or multiplied by six for hanging, stateful or 100+ CU methods. A method whose own timeout is longer gets that longer value. `--max-caller-relay-timeout` defaults to `0`, so by default the header cannot make the router hold a request any longer than it would without the header.

A value at or above the request's own budget turns [hedging](hedge.md) off for that request, because the per-attempt timeout is also the hedge interval. [Retry](retry.md) after a failed attempt still works, but a node that stops answering holds the request for the whole budget.

The response carries `Router-Relay-Timeout-Applied` with the per-attempt timeout actually used.

See [Directives](../../api/directives.md).

## When to tune

| Symptom | Adjust |
|---|---|
| p99 latency dominated by one slow attempt | lower `--min-relay-timeout` (hedge sooner) |
| Heavy methods (`debug_*`) hedged on every call | raise `router-relay-timeout` per request (up to the method's own budget), not the global floor. To go beyond that budget, set `--max-caller-relay-timeout` |
| Whole-relay timeouts in logs | raise `--default-processing-timeout`, or find out why retries do not succeed |
| Healthy upstreams are hedged on most requests | raise `--min-relay-timeout` to delay hedging; this does not extend the request budget |

## Common pitfalls

- **Setting the global floor ≥ overall.** At startup, `--min-relay-timeout` is capped to half `--default-processing-timeout`. To avoid hedging for one request, use a header window at or above its budget, within the header limits above.
- **Setting the window below upstream RTT.** Healthy nodes still answer, but every request gets hedged, so you pay for extra upstream calls on each one. If `smartrouter_hedge_total` tracks your request rate on healthy upstreams, raise the floor.
- **Header override below the floor.** The header is *not* clamped to `--min-relay-timeout`, only to `300ms`. If a client sends `router-relay-timeout: 100ms`, the attempt gets `300ms` even when `--min-relay-timeout` is `1s`. The flag only sets the server-derived default, not an explicit override.
- **Header override above the budget.** A client that asks for more than the request's own budget gets that budget, unless the operator set `--max-caller-relay-timeout`. Check `Router-Relay-Timeout-Applied` on the response to see what was used.

## Observability

There is no dedicated timeout counter. Timeouts show up in the latency, retry and error series:

| Metric | Meaning |
|---|---|
| `smartrouter_end_to_end_latency_milliseconds` | router-level end-to-end relay latency (histogram; ms buckets to 30 000) |
| `rpc_endpoint_end_to_end_latency_milliseconds` | per-endpoint latency; use it to find the slow upstream |
| `smartrouter_hedge_total` | requests that hedged because an attempt outlived its window |
| `smartrouter_retries_total` | retries triggered when an attempt returns an error |
| `smartrouter_total_errored` | relays that ultimately failed, including overall-budget exhaustion |
| Tracing | each attempt span has a duration and an outcome status |

See the [Metrics reference](../../reference/metrics.md#core-relay-health) for labels and types.
