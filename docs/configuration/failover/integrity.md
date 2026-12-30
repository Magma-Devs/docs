---
title: "Integrity"
description: "Skip nodes too far behind the chain tip before sending a latest-block request."
---

# Integrity

Integrity is a pre-request check that skips nodes too far behind the chain head. It protects against data quality issues when a single node lags.

## How it works

For latest-block requests, Smart Router compares each candidate node's observed block height with the freshest height seen across the pool. Nodes behind by more than `EndpointLagThreshold` are skipped for that request. If every node is behind, a request that is not cross-validated is sent once to the stale nodes instead of failing, and the log says `serving from stale fallback`. A pinned request fails instead. Concrete blocks and finalized, safe, earliest and pending tags bypass this gate.

The threshold is `max(allowed_block_lag_for_qos_sync × gap factor, 10)` blocks. The gap factor defaults to 2. There is no wait-for-catchup mode.

## When integrity helps

| Scenario | Integrity catches |
|---|---|
| Node lagging during a deploy or restart | pre-request lag check skips it |
| Node serving stale state from a hot fork | pre-request lag check (if the seen block is fresher elsewhere) |
| Node intermittently returning malformed responses | parser errors are handled by [retry](retry.md), not integrity |

## What integrity doesn't do

- It doesn't catch *wrong* data when nodes all agree on the wrong answer. For that, see [cross-validation](cross-validation.md).
- It doesn't prove that your own nodes hold the real chain. For that, see the [Node Integrity Check](../../deployment/integrity-check.md), a separate service.
- It does not validate signatures, Merkle proofs or anything cryptographic. Cache reorg detection is not cryptographic proof validation either.
- It does not check responses *after* they return. Once a node passes the lag filter, its response is accepted (subject to [retry](retry.md) on transport-level errors).

## Configuration

Set `allowed_block_lag_for_qos_sync` in the chain spec or tune the multiplier with `--consistency-block-gap-factor` (default 2, allowed 2 to 8; another value is ignored with a warning). Finalization distance and block time do not feed this threshold. See [`consistency_config.go`](https://github.com/Magma-Devs/smart-router/blob/main/protocol/relaycore/consistency_config.go).

## Observability

The pre-request lag filter has no dedicated counter. Use the consistency series and traces to observe it:

| Metric | Meaning |
|---|---|
| `smartrouter_consistency_total` | requests enforcing consistency (seen-block) |
| `smartrouter_consistency_success_total` / `smartrouter_consistency_failed_total` | consistency-enforced requests that succeeded / failed |
| `rpc_endpoint_latest_block` | per-endpoint head; compare endpoints to see which are lagging |
| `rpc_endpoint_url_latest_block` | per-url head of a provider with several node urls; shows one url lagging while the provider's other urls keep up (see [stuck or down](../../reference/metrics.md#telling-a-stuck-url-from-a-down-one)) |
| Tracing | the `smartrouter.filterEndpointsByConsistency` span carries `consistency.total`, `consistency.passed` and `consistency.rejected`; `relay_end` lists each skipped node with its `lag` and `threshold` |

See the [Metrics reference](../../reference/metrics.md#consistency) for labels and types.
