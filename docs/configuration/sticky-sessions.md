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

A session's choice lasts about two router epochs (30 minutes at the default `--epoch-duration`). After that, the next request picks a node again. A session leaves its node earlier only when that node is gone or down (see [When the session's node is gone or down](#when-the-sessions-node-is-gone-or-down)).

### A method the session's node has no URL for

A node URL can be restricted to some methods with [`methods`](config-file.md#methods-restricting-a-url-to-some-methods). When a session's node has no URL for a request's method, the request cannot go to that node:

1. The request is served by a node that has a URL for the method, picked for that request alone by the normal selection rules. A write goes to that one node, not to every node. If that node fails, the request is not retried on another one.
2. The session keeps its node for the methods that node serves. A filter created on it is still read on it.
3. Nothing is kept for the other node. Two such requests can be answered by different nodes, so a head read and the fetch that follows it may not agree when the session's node has no URL for either method. When two methods must agree, give the session's node a URL for both.

This holds with and without `--shared-state`.

Routers up to v1.7.6 do otherwise. Without `--shared-state`, the session moves to the node that served the request and stays there. With `--shared-state`, a request for that method fails until the session's choice expires.

## When to use it

| Scenario | Sticky session? |
|---|---|
| Two or more calls that must agree: read the head, then fetch that block | **Yes**. This is what it is for |
| Node-side state tied to one node, such as an `eth_newFilter` id or a subscription handle | **Yes** |
| Read-your-own-write after `eth_sendRawTransaction` | **Yes**. The write itself then goes to one node only, not to every node: a sticky write gives up the broadcast. Send the write without the header if you want the broadcast, and the follow-up reads with it |
| Independent single reads with no relationship to each other | No. Pinning gives up the optimizer's choice with no benefit |
| A specific node you already know by name | No. Use [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) |

## Configuration

Sticky sessions work across router replicas only when **all** of these are true:

| Requirement | How |
|---|---|
| A cache backend is configured | `cache-be:` in the [config file](config-file.md), or the [Redis / Valkey backend](../deployment/cache/redis.md) |
| Shared state is enabled | `--shared-state` ([CLI flags](../reference/cli.md)) |
| Every router replica runs v1.5.2 or later | Upgrade every replica. With the cache sidecar, upgrade the sidecar first (see [Upgrading from a release older than v1.5.2](#upgrading-from-a-release-older-than-v152)) |

If any of these is missing, each replica, or each older replica, keeps its own private table. The header still works **within** a single replica. Behind a load balancer, the same id can then reach a different node on each replica, which is the behaviour sticky sessions exist to prevent.

### Upgrading from a release older than v1.5.2

Upgrade the [cache sidecar](../deployment/cache/index.md) **before** the routers. A router on v1.5.2 or later with `--shared-state` stores session choices through calls that an older sidecar does not have. The router does not fall back to its own table when those calls fail. Every request with `router-stickiness` fails on that router until the sidecar is upgraded, and `smartrouter_csm_sticky_claims_total{outcome="error"}` rises. Requests without the header are served as usual.

The [Redis / Valkey backend](../deployment/cache/redis.md) has no sidecar, so only the routers need upgrading.

While the routers roll, a replica still on the older release does not read `router-stickiness` (releases before v1.7.0 read the session id under an older header name), so it picks a node for each request as if the header were absent. The same id can reach one node through such a replica and another node through the upgraded replicas. Sessions are shared across the fleet again once the last replica is upgraded.

## What happens when the session cannot be honoured

The guarantee is **route to the session's node, or fail**. While that node is up, the router never quietly serves the session from a different one, even when another node could answer. A silent switch to another node is the problem this feature exists to remove. There are two exceptions: a session whose node is gone or down moves to another node (see [below](#when-the-sessions-node-is-gone-or-down)), and a request for a method the session's node has no URL for is served by another node (see [above](#a-method-the-sessions-node-has-no-url-for)).

A request fails, and the session keeps its node, when:

- the node answers with an error. The request is not sent to a second node, because it may be a write;
- the node is busy, or too far behind the chain head for the request.

A request also fails when the cache backend that holds the session's choice is unreachable, unless this replica already holds the choice in memory.

### When the session's node is gone or down

The session moves to another primary node and stays there, even after the first node returns. This is what makes a session move:

| The session's node | One replica, no `--shared-state` | With `--shared-state` |
|---|---|---|
| is removed from the config, is blocked, or has no URL in rotation for the request | Moves | Moves, on every replica |
| is **down**: three requests in a row failed on one replica, and the node's last health poll failed too | Stays, until the node's URLs leave rotation after `--bench-after` failures in a row (default `50`) | Moves, on every replica |
| is busy, behind the chain head, or rate-limited | Stays | Stays |

A request the router refuses because the node is too far behind counts as one of the three failures once the node has stopped answering. A node that lags and still answers keeps its sessions.

With `--shared-state`, the replica that finds the node gone or down moves the session for the whole fleet. The other replicas follow within about 5 seconds.

What your client sees:

- **Removing a node from the config costs no failed request.** A node that goes down costs a few on each replica that serves the session: its requests there fail until three in a row have failed and the node's last health poll has failed too, or until that replica reads that another replica moved the session, within about 5 seconds.
- **The new node may not agree with the old one.** It can be a few blocks behind, and it does not have state that lives on one node, such as an `eth_newFilter` id. When `Router-Provider-Address` changes during a sequence, start the sequence again: read the head again, or create the filter again.
- **With no other primary to move to, the backups serve the session**, without a choice. Two calls can then be answered by different nodes. If the session's own node comes back before the choice expires, the session returns to it.

Routers up to v1.8.7 do otherwise. With `--shared-state`, every request of such a session fails until the node is back or the session's choice expires. With the [cache sidecar](../deployment/cache/index.md), this also holds while the sidecar is on v1.8.7 or earlier, so upgrade the sidecar as well as the routers. The [Redis / Valkey backend](../deployment/cache/redis.md) needs only the routers.

!!! info "Requests without the header are never affected"
    This applies only to traffic that carries `router-stickiness`. All other traffic is served as usual.

## Interaction with other directives

| Directive | Behaviour |
|---|---|
| [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) | Wins. Naming a node explicitly is the more specific instruction. With `router-select-provider-allow-retry: true`, a named node that has no URL for the request's method is passed over, and the session decides as it would without the header. Routers up to v1.7.6 refuse that request. |
| [Cross-validation](failover/cross-validation.md) | Wins. Cross-validation needs several nodes, so it cannot be pinned to one. |
| [`router-extension`](../api/directives.md#override-the-extension) | A session id used for both plain and `archive` calls gets a separate node for each. |
| [Retry](failover/retry.md) | Strict: the session node's answer, including an error, is returned. No retry or hedge changes nodes, and no `Router-Retries` header is sent. |
| The [cache](../deployment/cache/index.md) | Neither read nor written. A request with a session id is answered by the session's node, never from the cache, where another node's answer may sit, and its answer is not kept for requests without the header. |

## Trade-offs

- **Availability**: the guarantee is fail-closed, so a request fails rather than being served by another node. With `--shared-state`, a session whose node goes down loses a few requests before it moves. Without it, the session stays on that node until the node's URLs leave rotation. Traffic without the header is unaffected.
- **Node selection**: a session stays on the node chosen first, even if another becomes a better choice during the session. The router makes the choice again about every two epochs.
- **Latency**: the first request for a session on each replica needs one lookup in the cache backend. Later requests are answered from that replica's own memory, with one more lookup every 5 seconds while the session is active.

## Observability

| Metric | Meaning |
|---|---|
| `smartrouter_csm_sticky_claims_total{outcome="local_hit"}` | answered from this replica's own memory, with no round trip. This is the steady state |
| `{outcome="confirmed"}` | answered from this replica's own memory, after a lookup found the choice unchanged. At most one per session every 5 seconds |
| `{outcome="adopted"}` | used a choice another replica made. **Zero across a multi-replica fleet means replicas are not sharing.** Check the cache backend and `--shared-state` |
| `{outcome="claimed"}` | this replica made the choice |
| `{outcome="lost_race"}` | chose at the same moment as another replica and adopted the winning choice |
| `{outcome="moved"}` | the session's node was gone or down, so this replica moved the session to another node. **A rise means sessions are leaving a node** |
| `{outcome="error"}` | the cache backend could not be reached, so the request failed |
| `{outcome="no_candidate"}` | no primary was available to choose from, so a backup serves the request if there is one. This is a pool problem, not a cache problem |
| `{outcome="invalidated"}` | the request failed because the session's node could not serve it and the session could not be moved. A steady rise usually means the cache sidecar is on v1.8.7 or earlier |
| `smartrouter_csm_sticky_sessions` | live session choices held by this replica |

`error`, `no_candidate`, `invalidated` and `moved` are the series that rise when something is wrong. An alert on `error` alone shows healthy while sticky requests fail for another reason. `confirmed` and `moved` do not exist on routers up to v1.8.7.

See the [Metrics reference](../reference/metrics.md#smart-router-metrics) for labels and types.

## Related

- [Request headers](../api/directives.md) - every per-request directive
- [RPC node selection](projects/selection-policies.md) - how a node is chosen when no session id is present
- [Cache](../deployment/cache/index.md) - the backend that carries session choices between replicas
