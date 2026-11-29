---
title: "Sticky sessions"
description: "Send related requests to the same upstream node, so a sequence of calls sees one consistent view of the chain."
---

# Sticky sessions

Send a session id with your requests and Smart Router routes every request with that id to the **same upstream node**, across every router replica. Use it when a sequence of calls has to agree with each other.

Nodes in a pool do not stay exactly in sync. Two related calls answered by two different nodes can disagree, and that disagreement can look like missing data rather than an error.

## The problem it solves

An indexer follows the chain head and fetches each block under it:

```
1. eth_blockNumber                -> 21000000
2. eth_getBlockByNumber(21000000) -> the block
```

Call 1 can go to a node that is ahead, and call 2 to a node that is a few blocks behind. The second node does not have that block yet, so it returns an empty result:

```
eth_blockNumber                -> node-A (head 21000000) -> 21000000
eth_getBlockByNumber(21000000) -> node-B (head 20999997) -> null
```

Nothing has failed. The response is a normal `200` with `"result": null`, so no retry happens. The caller then records a gap in the chain that does not exist.

With a session id on both calls, they go to the same node and agree:

```
eth_blockNumber                -> node-A (head 21000000) -> 21000000
eth_getBlockByNumber(21000000) -> node-A                 -> the block
```

## Usage

```
router-stickiness: <your-session-id>
```

The value is any string you choose, such as a worker id, a batch id or a user id. Requests with the same value go to the same upstream.

```bash
# Both calls carry the same id, so both are served by the same node.
SESSION="ingest-batch-42"

HEAD=$(curl -sX POST http://127.0.0.1:3360 \
  -H 'Content-Type: application/json' \
  -H "router-stickiness: $SESSION" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' | jq -r .result)

curl -X POST http://127.0.0.1:3360 \
  -H 'Content-Type: application/json' \
  -H "router-stickiness: $SESSION" \
  -d "{\"jsonrpc\":\"2.0\",\"method\":\"eth_getBlockByNumber\",\"params\":[\"$HEAD\",false],\"id\":2}"
```

!!! warning "Send the id on **every** call in the sequence"
    A common mistake is to send it only on the second call. The first call then goes to any
    node, so the head can come from a node that the pinned request never reaches. The original
    problem comes back, even though the header seems to be in use.

## How it works

1. The first request for a session id picks a node using the normal [selection](projects/selection-policies.md) rules.
2. The router writes that choice to the cache backend, where every replica can read it.
3. Later requests with the same id go to that node, on any replica.
4. The choice is claimed **first-writer-wins**. If two replicas pick at the same moment, one write wins and the other replica adopts it, so the replicas do not disagree.

A session's choice lasts about two router epochs (30 minutes at the default `--epoch-duration`). After that, the next request picks a node again.

### A method the session's node has no URL for

A node URL can be restricted to some methods with [`methods`](config-file.md#methods-restricting-a-url-to-some-methods). When a session's node has no URL for a request's method, the request cannot go to that node. The session then gets a **second node**:

1. The first such request picks a node that has a URL for the method, by the normal selection rules.
2. That node is kept for every method the session's first node has no URL for. A head read and the fetch that follows it are answered by the same node.
3. The session keeps its first node for the methods that node serves. A filter created on it is still read on it.
4. The second node is a choice of its own. It lasts about two router epochs from when it was picked, like the session's own choice, but on its own schedule. With `--shared-state` it is written to the cache backend and claimed first-writer-wins, so every replica uses the same second node. Without it, each replica keeps its own in memory, as it does the session's own choice.

If the second node has no URL for a later method either, that method gets a third node the same way, and so on. Each method stays on the node it got until that choice expires.

## When to use it

| Scenario | Sticky session? |
|---|---|
| Two or more calls that must agree: read the head, then fetch that block | **Yes**. This is what it is for |
| Node-side state tied to one node, such as an `eth_newFilter` id or a subscription handle | **Yes** |
| Read-your-own-write after `eth_sendRawTransaction` | **Yes**. The write itself then goes to the session's node for that method only, not to every node: a sticky write gives up the broadcast. Send the write without the header if you want the broadcast, and the follow-up reads with it |
| Independent single reads with no relationship to each other | No. Pinning gives up the optimizer's choice with no benefit |
| A specific node you already know by name | No. Use [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) |

## Configuration

Sticky sessions work across router replicas only when **both** of these are true:

| Requirement | How |
|---|---|
| A cache backend is configured | `cache-be:` in the [config file](config-file.md), or the [Redis / Valkey backend](../deployment/cache/redis.md) |
| Shared state is enabled | `--shared-state` ([CLI flags](../reference/cli.md)) |

If either is missing, each replica keeps its own private table. The header still works **within** a single replica. Behind a load balancer, the same id can then reach a different node on each replica, which is the behaviour sticky sessions exist to prevent.

## What happens when the session cannot be honoured

The guarantee is **route to the session's node for the request's method, or fail**. That node is the session's own node, or, for a method its node has no URL for, the session's second node (see [above](#a-method-the-sessions-node-has-no-url-for)). The router never quietly serves the request from a different node. A silent switch to another node is the problem this feature exists to remove, so the router does not do it, even when another node could answer.

A request fails if that node cannot serve it (it is busy, or behind the block the request needs), or if the cache backend that holds the session's choice is unreachable. A node taken out of rotation by health checks is replaced: within one replica, the session moves to a new node for those methods. With `--shared-state`, requests fail until the node is back or the session's choice expires.

!!! info "Requests without the header are never affected"
    This applies only to traffic that carries `router-stickiness`. All other traffic is served as usual.

## Interaction with other directives

| Directive | Behaviour |
|---|---|
| [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) | Wins. Naming a node explicitly is the more specific instruction. With `router-select-provider-allow-retry: true`, a named node that has no URL for the request's method is passed over, and the session's node for the method answers. |
| [Cross-validation](failover/cross-validation.md) | Wins. Cross-validation needs several nodes, so it cannot be pinned to one. |
| [`router-extension`](../api/directives.md#override-the-extension) | A session id used for both plain and `archive` calls gets a separate node for each. |
| [Retry](failover/retry.md) | A retry after a real error goes to a different node on purpose. |

## Trade-offs

- **Availability**: the guarantee is fail-closed, so a request fails rather than being served by another node. Traffic without the header is unaffected.
- **Node selection**: a session stays on the node chosen first (and on its second node, for methods the first has no URL for), even if another becomes a better choice during the session. The router makes the choice again about every two epochs.
- **Latency**: the first request for a session on each replica needs one lookup in the cache backend. Later requests are answered from that replica's own memory.

## Observability

| Metric | Meaning |
|---|---|
| `smartrouter_csm_sticky_claims_total{outcome="local_hit"}` | answered from this replica's own memory, with no round trip. This is the steady state. A request for a method the session's node has no URL for resolves two choices, the session's and its second node's, so it adds two to these counts |
| `{outcome="adopted"}` | used a choice another replica made. **Zero across a multi-replica fleet means replicas are not sharing.** Check the cache backend and `--shared-state` |
| `{outcome="claimed"}` | this replica made the choice |
| `{outcome="lost_race"}` | chose at the same moment as another replica and adopted the winning choice |
| `{outcome="error"}` | the cache backend could not be reached, so the request failed |
| `{outcome="no_candidate"}` | no upstream was available to choose from. This is a pool problem, not a cache problem |
| `{outcome="invalidated"}` | a stored choice was dropped because its node could not serve |
| `smartrouter_csm_sticky_sessions` | live session choices held by this replica. A session's second (or third) node is a choice of its own, so such a session holds two (or more) |

`error`, `no_candidate` and `invalidated` are the series that rise when something is wrong. An alert on `error` alone shows healthy while sticky requests fail for the other two reasons.

See the [Metrics reference](../reference/metrics.md#smart-router-metrics) for labels and types.

## Related

- [Request headers](../api/directives.md) - every per-request directive
- [RPC node selection](projects/selection-policies.md) - how a node is chosen when no session id is present
- [Cache](../deployment/cache/index.md) - the backend that carries session choices between replicas
