---
title: "Request headers"
description: "Headers you send with one request to bypass the cache, pin a specific provider, or override routing while debugging."
---

# Directives

Directives are request headers that change how Smart Router handles one request. Use them when the default routing, caching, or timeout policy is not what you want for that call.

You send them as HTTP headers, or as call metadata on a gRPC listener ([Over gRPC](#over-grpc)).

The `router-*` and `Router-*` header names on this page are available from v1.7.0. The strict pin and `router-select-provider-allow-retry` are from v1.7.1. `router-cross-validation-groups` is from v1.8.1.

## Request headers at a glance

| Header | Effect |
|---|---|
| `router-select-provider` | [Pin](#pin-to-a-specific-node) the request to one named upstream. The cache is neither read nor written. |
| `router-select-provider-allow-retry` | `true` lets [failover](../configuration/failover/index.md) policies use the rest of the pool after the [pinned](#pin-to-a-specific-node) upstream fails. |
| `router-stickiness` | [Keep a session](#keep-a-session-on-one-node) on one upstream across replicas. The cache is neither read nor written. |
| `router-providers-block` | [Exclude](#steer-node-selection) named nodes (comma-separated). The cache is neither read nor written. |
| `router-extension` | [Force an extension](#override-the-extension) such as `archive`. |
| `router-force-cache-refresh` | [Bypass the cache](#force-a-cache-refresh) for this request. The answer is not cached. |
| `router-relay-timeout` | [Override the per-attempt timeout](#override-the-per-attempt-timeout) (Go duration). |
| `router-cross-validation-max-participants` + `router-cross-validation-agreement-threshold` | [Request cross-validation](#request-cross-validation). |
| `router-cross-validation-groups` | [Limit cross-validation](#limit-cross-validation-to-some-groups) to the nodes of the named groups (comma-separated `group-label` names). |
| `router-debug-relay` | [Verbose per-attempt logging](#enable-debug-logging-for-one-request) for this request. |

Each header has its own section below. The router sends metadata back in [response headers](#response-headers).

## Pin to a specific node

```
router-select-provider: <upstream-name>
```

This header **pins** the request to one named upstream. It skips the QoS optimizer. When the request reaches selection, the named upstream serves it. If that upstream fails, the request fails with it: no retry or hedge goes to another node. Add `router-select-provider-allow-retry: true` to let [failover](../configuration/failover/index.md) policies apply to the rest of the pool after the named upstream fails.

The name can be a `direct-rpc` (primary) node or, from v1.8.6, a [backup](../configuration/failover/backup.md#pinning). Up to v1.8.5, naming a backup fails the request. The request also fails, and no other node is tried, when the pinned node is blocked, is busy, or does not serve the request. On JSON-RPC, Tendermint RPC and REST the reply is `500` with `PROVIDER_UNAVAILABLE` and `The selected provider cannot be asked.`, and the router's log line names the cause: `Selected provider not available` (a blocked node, or one that does not serve the request), `Selected provider cannot be retried` (a busy node) or `Selected provider name matches more than one provider` (a name that matches two nodes whose names differ only in letter case, and is spelled like neither). A write on JSON-RPC or Tendermint RPC gets `200` with the same code and `Router-Write-Outcome: not_sent`. A name the router has no node for is refused with HTTP 400, `REQUEST_REFUSED` and `Selected provider is not configured.` (gRPC `INVALID_ARGUMENT`).

!!! note "A pinned request is never answered from the cache, and never fills it"
    The router does not read the response cache for a request that carries
    `router-select-provider`, so the named node answers it, or the request fails (with
    `router-select-provider-allow-retry: true`, a retry can go to another node). The answer
    is not written to the cache either: the caller asked
    for that node's view, and the cache holds the chain's answer. The same holds for
    [`router-stickiness`](#keep-a-session-on-one-node). It holds too for a request
    that only excludes nodes with [`router-providers-block`](#steer-node-selection). Up to
    v1.8.5, that request skipped the read but its answer was written.

    On v1.6.7 and earlier, the cache was read first: a pinned request with a warm entry was
    answered from the cache and never reached the named node, even when that node was
    unreachable. On v1.7.1 and earlier, the pinned node's answer was still written to the cache.

!!! warning "`Router-Provider-Address` is a response header, not a request directive"
    To pin a request, send **`router-select-provider`**. The router only sends
    `Router-Provider-Address` on the *response*, to name the node that served the request
    (see [Response headers](#response-headers)). If you send it as a *request* header, it
    has no effect and the router silently ignores it.

**When to use:** debugging an upstream, an A/B comparison of responses, or a sequence of calls on a node you choose, where an answer from another node would be wrong. For example, you read the chain head from that node and then fetch that block, or you use state that exists only on that node.

```bash
curl -X POST http://127.0.0.1:3360 \
  -H 'Content-Type: application/json' \
  -H 'router-select-provider: my-eth-upstream-1' \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

To pin a gRPC call, send the same header as call metadata. See [Over gRPC](#over-grpc).

Because only the named node answers, a pinned request also checks that node. Use it for a
health check, or to compare two nodes on the same query. If the node is unreachable, the
request fails with an error instead of returning a cached answer. Do not add
`router-select-provider-allow-retry` to such a check: with it, a retry can go to another node.

!!! note "A pinned write goes to one node only"
    A write, such as `eth_sendRawTransaction`, is normally sent to every node at once, so one
    node dropping the transaction does not lose it. A pin means "only this node" for reads and
    writes alike: a write that carries `router-select-provider` (or [`router-stickiness`](#keep-a-session-on-one-node))
    is sent to one node only and gives up that broadcast. The reply's
    [`router-fast-tx-participants`](#response-headers) header names the nodes that received the write.
    To keep the broadcast, send writes without a pin. With `router-select-provider-allow-retry: true`,
    a write whose named node has no URL for its method goes to the rest of the pool and is
    broadcast as usual. Routers up to v1.7.6 refuse such a write even with that header, so it
    reaches no node.

## Keep a session on one node

```
router-stickiness: <your-session-id>
```

This header sends every request with the same id to the same upstream, on every router replica. The value is any string you choose, such as a worker id, a batch id, or a user id.

Unlike with `router-select-provider`, you do not name the node. The router picks one on the first request and keeps the rest of the session on it.

**When to use:** a sequence of calls whose answers have to agree with each other. For example, you read the chain head and then fetch that block. A node a few blocks behind would return an empty result for a block that exists.

!!! warning "Send the id on **every** call in the sequence"
    If you send it only on the later call, the first call is not pinned. Different nodes
    can then answer the two calls, which is the problem this header exists to prevent.

```bash
curl -X POST http://127.0.0.1:3360 \
  -H 'Content-Type: application/json' \
  -H 'router-stickiness: ingest-batch-42' \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

To work across replicas, the header needs a cache backend and `--shared-state`. Without them, it only applies within a single replica. If the chosen node is busy or too far behind the chain head, the request fails. No other node serves it. A session whose node is gone moves to another node and stays there, and with `--shared-state` so does a session whose node is down (see [When the session's node is gone or down](../configuration/sticky-sessions.md#when-the-sessions-node-is-gone-or-down)). A write in the session goes to that node only, without the usual broadcast to every node (see [A pinned write](#pin-to-a-specific-node)).

One case is decided by configuration: a request for a method the chosen node has no URL for (a node URL [`methods`](../configuration/config-file.md#methods-restricting-a-url-to-some-methods) list) is served by another node, picked for that request alone, and the session keeps its node. See [Sticky sessions](../configuration/sticky-sessions.md#a-method-the-sessions-node-has-no-url-for) for the full behaviour, its limits, and what routers up to v1.7.6 do.

## Force a cache refresh

```
router-force-cache-refresh: true
```

This header keeps the request out of the cache both ways. The router does not look the request up, so the relay goes upstream. It does not write the answer to the cache either. You get a fresh answer, and nothing changes for anyone else. An entry already in the cache stays as it was, and requests without the header keep getting it until it expires.

The header's **presence** triggers the refresh, not its value. `router-force-cache-refresh: false` (or any other value) still forces it. Send the header only when you want a refresh.

**When to use:** you want a node's answer and not the cache's: a suspected stale entry, a suspected reorg, or a check after a deploy. A request that names, keeps or excludes a node already skips the cache (see [the pin note](#pin-to-a-specific-node)).

!!! note "v1.7.6 and earlier wrote the answer to the cache"
    On those versions the router wrote the refreshed answer to the cache, replacing the
    entry for every later request without the header. From v1.8.0 a refresh does not change
    the cache.

```bash
curl -X POST http://127.0.0.1:3360 \
  -H 'Content-Type: application/json' \
  -H 'router-force-cache-refresh: true' \
  -d '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0x1234567",false],"id":1}'
```

## Override the per-attempt timeout

```
router-relay-timeout: 12s
```

This header sets the timeout for each upstream attempt of this request. That is how long the router waits on one node before it also tries the next one. The value is any Go duration string (`500ms`, `5s`, `1m30s`). The router keeps the value within these bounds:

- The router ignores a zero or negative value, and also a value that does not parse. The request then keeps the router's own timeout.
- The router raises a value under `300ms` to `300ms`. It does *not* raise the value to the `--min-relay-timeout` floor, so a client can still ask for less than that floor.
- The router lowers a value above the request's own budget to that budget. The own budget is what the request gets with no header. It is `--default-processing-timeout`, doubled for methods of 50 CU or more. Hanging, stateful or 100+ CU methods get six times the flag value. A method whose own timeout is longer than that keeps its own timeout (Bitcoin's `sendrawtransaction` gets about 20 minutes). An operator can let clients go further, up to `--max-caller-relay-timeout` (default `0`: no extension).

A value at or above the request's own budget turns hedging off for that request. The attempt timeout is also the hedge interval, so the two become equal. Retrying after a failed attempt still works, but a node that stops answering holds the request for the whole budget.

The response carries [`Router-Relay-Timeout-Applied`](#response-headers) with the timeout the router actually used.

**When to use:** known-fast methods where you do not want to wait (hedge sooner), or known-slow methods (`debug_traceTransaction` on a deep block) within their own budget.

## Enable debug logging for one request

```
router-debug-relay: true
```

This header writes verbose per-attempt logs for this request only. The global log level does not change.

**When to use:** investigating a specific failure that users can see, without flooding the logs.

## Steer node selection

These headers change which upstream(s) the request can use:

```
router-select-provider: my-eth-upstream-2
router-providers-block: my-eth-upstream-3,my-eth-upstream-4
```

| Header | Effect |
|---|---|
| `router-select-provider` | Pin one named node for this request (the [pin](#pin-to-a-specific-node) header). The cache is neither read nor written. |
| `router-providers-block` | Comma-separated nodes to **exclude** from selection for this request. Selection picks from the rest of the pool. The cache is neither read nor written, so an answer an excluded node gave earlier is never returned from it. |

You can exclude any number of nodes. The router ignores spaces around the commas. The exclusion also applies to backup nodes. If the list covers every node that could serve the request, the request fails. On JSON-RPC and Tendermint RPC a read gets `500` with `PROVIDER_UNAVAILABLE` and `No provider this request could be sent to can be asked.`, and a write gets `200` with the same code and `Router-Write-Outcome: not_sent`. REST refuses the request with `400` and `REQUEST_REFUSED`. A request for an extension such as `archive` is the exception: when the list covers every node with the extension, an ordinary node serves it without the extension, as in [Override the extension](#override-the-extension). The router never falls back to a node you excluded.

**When to use:** to avoid a node you have seen misbehave, or to force a comparison against a specific one. Failover still applies across the nodes that remain eligible.

## Override the extension

```
router-extension: archive
```

This header forces a request onto an extension (e.g. `archive`). Without it, the router infers the extension from the requested block. The value is case-insensitive. Only nodes whose config declares the matching add-on are eligible. See the per-chain [Upstream capabilities](../reference/chains/ethereum.md#upstream-capabilities).

If **no** node on the router can take the request with the add-on, the router does not refuse the request. That is the case when no node declares it, when the nodes that declare it failed their check or were unreachable at startup, or when [`router-providers-block`](#steer-node-selection) excludes them. An ordinary node serves it without the extension, and the response carries `Router-Extension-Unavailable` naming what was dropped. Treat such an answer as coming from a node without the extension. For `archive`, a historical query may come back incomplete or empty. The router also logs a warning once per extension, so the operator can add a node that supports it.

**When to use:** a historical query the router would otherwise route to a non-archive node. This includes any read of old data that names a block or transaction by hash, such as `eth_getTransactionReceipt`, `debug_traceTransaction` or an `eth_call` with a `{"blockHash": …}` block object. The router cannot tell from a hash how old the block is, so it never routes these to archive on its own. See [Retry](../configuration/failover/retry.md).

## Request cross-validation

```
router-cross-validation-max-participants: 3
router-cross-validation-agreement-threshold: 2
```

These headers send this request to `max-participants` nodes in parallel. The router returns only when `agreement-threshold` of them return matching responses. You must send both headers together. Operator policy applies: an operator can mandate, cap, or forbid cross-validation per method. See [Cross-validation](../configuration/failover/cross-validation.md).

**When to use:** reads that must be correct (`eth_getLogs`, `debug_*`, `eth_call` at a fixed block), where one lying node is not acceptable. It multiplies upstream cost, so pair it with caching.

### Limit cross-validation to some groups

```
router-cross-validation-max-participants: 2
router-cross-validation-agreement-threshold: 2
router-cross-validation-groups: external
```

`router-cross-validation-groups` limits the request to the nodes of the groups you name. The value is one [`group-label`](../configuration/config-file.md#direct-rpc-upstream-nodes), or several separated by commas. Names are case-sensitive. Nodes with no label are the group `default`.

Send it together with the two headers above. On a read with no cross-validation, the header alone is refused. See [Ask only some groups](../configuration/failover/cross-validation.md#ask-only-some-groups) for what is refused, where the header is ignored, and how to check which nodes were asked.

**When to use:** the answer must come from some of your nodes only. For example, ask what your third-party nodes agree on, without an answer from your own nodes.

## Combining directives

You can send several directive headers on one request:

```bash
curl -X POST http://127.0.0.1:3360 \
  -H 'Content-Type: application/json' \
  -H 'router-select-provider: my-eth-upstream-2' \
  -H 'router-relay-timeout: 30s' \
  -H 'router-debug-relay: true' \
  -d '{"jsonrpc":"2.0","method":"debug_traceTransaction","params":["0x..."],"id":1}'
```

## Over gRPC

A gRPC listener reads the same directives from **call metadata**. gRPC sends metadata as HTTP/2 headers, and the router parses it the same way as the headers of an HTTP request. Use the same names as above:

```bash
grpcurl -plaintext \
  -H 'router-select-provider: my-cosmos-upstream-1' \
  127.0.0.1:3361 \
  cosmos.bank.v1beta1.Query/TotalSupply
```

In code, attach the metadata to the call:

=== "Go"

    ```go
    ctx := metadata.AppendToOutgoingContext(ctx, "router-select-provider", "my-cosmos-upstream-1")
    resp, err := client.TotalSupply(ctx, &banktypes.QueryTotalSupplyRequest{})
    ```

=== "Python"

    ```python
    response = stub.TotalSupply(request, metadata=[("router-select-provider", "my-cosmos-upstream-1")])
    ```

The [response headers](#response-headers) come back as response metadata with lowercase names. `router-provider-address` names the upstream that served the call, and `grpcurl -v` prints it.

## Response headers

Smart Router adds metadata to every response about how the relay was served. These headers are the main signal for debugging routing and failover from the client side. A failed request carries them too, both when a node's error is passed back and when the router answers with its own error because no node answered. A request the router refused before asking any node, for example a [pin](#pin-to-a-specific-node) on a node it cannot use or `No pairings available.`, carries `Router-Guid` and the headers about the request itself, such as `Router-Relay-Timeout-Applied` when the request sent `router-relay-timeout`. It has no `Router-Provider-Address` and no `Router-Retries`, because no node was asked. On JSON-RPC, a request the router turned away before it began routing it, such as a body that is not valid JSON, carries no `Router-Guid`. Neither does a cross-validated request refused with `insufficient-capacity` or `insufficient-groups`. See [What the caller gets](../configuration/failover/backup.md#what-the-caller-gets-when-neither-tier-can-serve).

| Header | Meaning |
|---|---|
| `Router-Provider-Address` | The node that finally served the response. When the request was retried or hedged, it is a comma-separated list of every node asked, in the order they were asked, with the node whose answer was returned last. When no node answered, it lists the nodes asked. The literal value **`Cached`** means the [cache](../deployment/cache/index.md) answered and the router contacted *no* node. A request that carries `router-select-provider`, `router-stickiness` or `router-providers-block` is never answered from the cache, so it never reads `Cached`. No header marks a [backup](../configuration/failover/backup.md). Compare the names with your `backup-direct-rpc` list. |
| `Router-Retries` | Number of attempts after the first, retries and hedges alike, including a hedge still running when the reply was built. Absent when `0`, and always absent on a write. A pinned request, one with `router-stickiness` or with `router-select-provider` but not `router-select-provider-allow-retry: true`, makes one attempt, so it never carries this header. |
| `Provider-Latest-Block` | Latest block the serving node reported. |
| `router-hedge-triggered` | `true` when the router sent a parallel [hedged](../configuration/failover/hedge.md) attempt for this request. Absent otherwise; never `false`. |
| `router-fast-tx-participants` | On a write only: the nodes the router sent it to, in brackets and space-separated, e.g. `[node-a node-b]`. A single name means the write was not broadcast, for example because it was [pinned](#pin-to-a-specific-node). |
| `Router-Write-Outcome` | On a write: what became of it across the nodes it went to. On GraphQL: `accepted`, `rejected`, `unknown` (it may have run) or `not_sent`. On JSON-RPC, `accepted` on an EVM transaction send that a node served or answered `already known` (see [A write a node holds is accepted](../configuration/failover/backup.md#a-write-a-node-holds-is-accepted)). Otherwise, on JSON-RPC and Tendermint RPC, only when no node accepted the write: `unknown`, `not_sent`, or `rejected` when the nodes refused it with `401`, `402` or `403`. A node's own JSON-RPC answer to the write, such as `nonce too low`, is passed on without it. On gRPC, on a Cosmos `BroadcastTx`, a Concordium `SendBlockItem` or a Sui `ExecuteTransaction`: `accepted`, `rejected`, `unknown` or `not_sent`. A node's own `INVALID_ARGUMENT` is passed on without it. On REST, only when no node accepted the write: `unknown`, `not_sent`, or `rejected` when every node refused it with `401`, `402` or `403`; a node's own answer is passed on without it. See [Writes](../interfaces/jsonrpc.md#writes), [Writes](../interfaces/grpc.md#writes), [Writes](../interfaces/graphql.md#writes) and [On REST](../configuration/failover/backup.md#on-rest). |
| `Router-Tx-Hash` | Next to `Router-Write-Outcome`: the transaction's hash, when the router can compute it from the request. It can for an EVM raw transaction (`eth_sendRawTransaction`), a Solana `sendTransaction`, a Sui transaction on GraphQL, a Cosmos `BroadcastTx` or a Concordium `SendBlockItem` on gRPC, and a REST transaction submit on a chain the router has a formula for, such as a Cosmos SDK broadcast. On gRPC, and for a ZKsync EIP-712 transaction a node served on JSON-RPC, the hash can also come from the node's reply. On REST, a hash the node's reply names comes first. On `unknown`, look it up before signing again. |
| `Router-Guid` | Unique request id. Use it to find the request in logs and traces. |
| `Router-Error` | gRPC only, as a trailer on a reply the router writes itself: the router error's name, for example `NO_PROVIDER_ANSWER`, the same as the reason of the status's `google.rpc.ErrorInfo` detail. A node's reply never carries it. Routers up to v1.8.0 do not send it. See [Replies the router writes](../interfaces/grpc.md#replies-the-router-writes). |
| `Router-Errored-Providers` | Nodes that errored on this request. |
| `Router-Node-Errors-Providers` | Nodes that returned a node-level error. |
| `router-identified-node-error` | The body is a node error that the router recognised, not a router failure. Present whether the error came from a live node or from a cache replay. From v1.8.1, on a JSON-RPC or Tendermint RPC [batch](../interfaces/jsonrpc.md#batches), it is also set when any element is an error while the others answered, so read each element. Such a batch is never cached and never served from the cache. **Not always a fault signal:** on an XRP Ledger `submit` it also marks a ledger verdict such as `tefPAST_SEQ`, and on a Cosmos broadcast (`POST /cosmos/tx/v1beta1/txs`) a refusal such as an account sequence mismatch (see [Cosmos broadcast refusals](../reference/error-codes.md#cosmos-broadcast-refusals)). In both cases the node answered correctly and is not penalised. |
| `Router-Reported-Providers` | Nodes reported as misbehaving. |
| `Router-Version` | Router build serving the request. |
| `Router-Extension-Unavailable` | Comma-separated extensions requested with [`router-extension`](#override-the-extension) that no node on this router offers, or that no node could serve for this request (for example, the only `archive` node is out of rotation). The response was served **without** them. Absent when every requested extension was honoured. |
| `Router-Relay-Timeout-Applied` | The per-attempt timeout the router used, as a Go duration, after [bounding `router-relay-timeout`](#override-the-per-attempt-timeout). Only present on a request that sent that header. When the router ignored the value, it carries the router's own timeout. Absent on a request the router turned away before it began routing it, such as a body that is not valid JSON or a method the chain spec turns off, and on a cross-validated request refused with `insufficient-capacity` or `insufficient-groups`. |
| `router-selection-stats` | Node-selection debug stats. Only present when the router runs with `--enable-selection-stats`. |

When cross-validation runs, the router also returns `router-cross-validation-status`, `router-cross-validation-all-providers` (the nodes asked), `router-cross-validation-agreeing-providers`, `router-cross-validation-disagreeing-providers` and `router-cross-validation-pending-providers` (queried providers whose answer had not arrived when the reply was built). On failure, it also returns `router-cross-validation-failure-reason` (`no-agreement`, `insufficient-responses`, `diversity-unmet`, `group-quorum-unmet`, or a structural `insufficient-capacity` / `insufficient-groups`).

A failed quorum also returns `router-cross-validation-plurality-size` and `router-cross-validation-plurality-providers`. They show how many providers returned the most common response, and which ones (sorted, comma-separated). The providers list is empty on a tie. The size is `0` when no non-empty response arrived. These headers name who came closest, not who was right, so `router-cross-validation-disagreeing-providers` still lists every provider that answered. A structural `insufficient-capacity` / `insufficient-groups` failure queries no provider and returns neither header.

On HTTP, a header value with a control character in it, a byte below `0x20` or the byte
`0x7F`, goes with each such byte, and each `%` in the value, percent-encoded, for example
`%00` and `%25`. Any other value goes as it is.

### Upstream response headers

The headers above are the router's own. An upstream node's response headers are not passed
through. The reply keeps only what a client needs to decode the body (`Content-Type`,
`Content-Encoding`) and the headers the chain's spec declares in the reply direction for
that API interface. For example, a Cosmos chain's REST and gRPC replies keep its
block-height header (`x-cosmos-block-height`), and every Aptos route keeps Aptos's
ledger-state headers (`x-aptos-chain-id`, `x-aptos-ledger-version`,
`x-aptos-ledger-timestampusec`, `x-aptos-epoch`, `x-aptos-ledger-oldest-version`,
`x-aptos-block-height`, `x-aptos-oldest-block-height`, `x-aptos-cursor`). A vendor's edge and
product headers (`server`, `cf-ray`, its CORS policy, cookies, quota counters) are dropped,
and so is any header an upstream sends under a router-owned name. When the router returns a
node's failed answer over HTTP, such as its `429` or a `503`, it carries the node's
`Retry-After` as the node sent it. The router also reads that header to decide how long to
[hold the node off](../configuration/failover/retry.md#rate-limited-upstreams), and a reply
the router writes itself never carries one. Up to v1.8.1 the router did not forward the node's
`Retry-After`. The `Date` header is the router's own. A cached reply is filtered the same way
when it is served, from either cache tier.

An answer under any status but a `2xx` that a node sends in a content coding (`gzip`,
`deflate`, `br`, `zstd`, or several of them) is decoded before the router reads it, within
1 MiB across its codings. It goes back decoded, without a `Content-Encoding`, whatever coding
the node sent it in. A coding name the router does not know, on a body that is JSON as it
came, is read as no coding. Routers v1.8.2 and v1.8.3 decode only a `5xx` or a `429` this way,
and not a `501` on REST and GraphQL. Up to v1.8.1 the router decodes only a lone `gzip`,
with no limit, and reads any other coding as it came.

The router cannot check such an answer when it cannot decode it, so from v1.8.2 it never
forwards one: a coding it does not decode, a body that does not decode as its
`Content-Encoding` says, or one whose decode runs past 1 MiB. A `429` goes back as the node's `429`, with its `Retry-After`
and no body. Any other status counts as no answer: the router tries another node, and answers
`502` with its own `NO_PROVIDER_ANSWER` error when none answers (on GraphQL, `500` for a `4xx`
or a `501`). A write that every node answered this way gets `OUTCOME_UNKNOWN`, because it may
have run.

## Operator restrictions

Smart Router honours the request directives above as a fixed set. There is no per-header, server-side setting to disable one directive, such as node pinning. The only restriction an operator can configure is **cross-validation policy**: an operator can mandate, cap, or forbid cross-validation per `(chain, interface, method)` in the config file. See [Cross-validation](../configuration/failover/cross-validation.md) and [the config file](../configuration/config-file.md#cross-validation).
