---
title: "Error codes"
description: "Reference of Smart Router error codes and what each one means."
---

# Error codes

This page lists the internal error codes Smart Router assigns to upstream failures, so
you can look up a code from the router's logs or metrics and see whether it is retried.

Smart Router classifies every upstream failure into an internal **error code**. The
router uses it for logging, metrics, and retry decisions. Each code has a name, a layer,
and a **retryable** flag. The failover state machine reads this flag to decide whether
to rotate to another node.

!!! info "These codes are internal - clients never see them"
    Smart Router is a transparent hop. Your client always receives the **original**
    error from the upstream node, unchanged: the same JSON-RPC / HTTP / gRPC error you
    would get from the node directly. Router error codes appear only in the router's
    **logs** and in the [`smartrouter_errors_total`](metrics.md#classified-errors-smartrouter_errors_)
    metric. Use this page to read those logs and metrics, not to handle codes on the
    wire.

The codes, with their names and retryable flags, live in
[`protocol/common/error_codes.go`](https://github.com/Magma-Devs/smart-router/blob/main/protocol/common/error_codes.go).
The rules that map a node's reply to a code live in
[`protocol/common/error_classifier.go`](https://github.com/Magma-Devs/smart-router/blob/main/protocol/common/error_classifier.go).

## The four layers at a glance

| Layer | Range | Category | Means | Typical retryable? |
| --- | --- | --- | --- | --- |
| [`PROTOCOL_*`](#layer-a-protocol-errors-protocol_-10001999) | 1000s | Internal | The router's own internals: connection, session, consistency. | Mixed: transport and consistency errors can retry; no-provider, canceled, rate-limit, batch-size, session/CU and subscription errors are terminal |
| [`NODE_*`](#layer-b-node-errors-node_-20002999) | 2000s | External | The node responded with an error (5xx, rate-limit, syncing, method-not-found). | Mixed |
| [`CHAIN_*`](#layer-c-blockchain-errors-chain_-30003999) | 3000s | External | The chain's execution/state layer (revert, nonce, block-not-found). | Mixed |
| [`USER_*`](#layer-d-user-errors-user_-40004999) | 4000s | External | The client sent a bad request (malformed JSON, invalid params). | **No** |

**General rule:** `PROTOCOL_*` / `NODE_*` 5xx errors are infrastructure noise that
failover absorbs. A spike in `CHAIN_*` or `USER_*` usually means a client or contract
problem, not a problem with your deployment.

## Where you'll see these

In **logs** (structured fields on every classified failure):

```json
{"level":"warn","error_name":"NODE_RATE_LIMITED","error_category":"external",
 "retryable":true,"chain_id":"ETH1","chain_error_code":429,
 "chain_error_message":"429 Too Many Requests","provider":"eth-publicnode"}
```

In **metrics** (`smartrouter_errors_total`, labelled by name/category/retryability/chain):

```promql
# Which errors are firing, by name?
sum by (error_name) (rate(smartrouter_errors_total[5m]))

# Terminal (non-retryable) errors only - these reach the client
sum by (error_name) (rate(smartrouter_errors_total{retryable="false"}[5m]))
```

## Debugging with error codes

| You see… | Likely cause | Next step |
| --- | --- | --- |
| `NODE_RATE_LIMITED` climbing | A node is throttling you | Add upstreams, or check your node plan; failover already spreads load. |
| `PROTOCOL_NO_PROVIDERS` | No node was left in the pool for a relay | Every node was excluded. Check health and the [circuit breaker](../configuration/failover/circuit-breaker.md). |
| `CHAIN_STATE_PRUNED` on historical queries | The request reached a non-archive node | Mark archive upstreams with the `archive` addon; see [config](../configuration/config-file.md). |
| `NODE_METHOD_NOT_FOUND` from one node | That node does not expose the method | Retried on another node, and the refusing node is not penalised. If every node refuses, confirm that the chain spec exposes it. |
| `NODE_DATA_NOT_HELD` on a REST chain | A node answered 404: it does not hold the data, has not seen it yet, or has pruned it | Retried on another node, not scored. Normal for clients polling an unmined transaction. If it comes from historical queries, mark archive upstreams. |
| `NODE_ACCESS_DENIED` from one provider | That provider refused the router: credentials, plan or quota, WAF or IP rule, region | Retried on another node, not a fault. Fix the credentials or plan for that URL. |
| `USER_*` spike | Clients sending bad requests | Not an infrastructure issue. Inspect the client that sends them. |
| `CHAIN_EXECUTION_REVERTED` | Contract reverted | Expected for failing `eth_call` calls and simulations. Terminal, not retried. |

## How classification works

The router classifies errors with a two-level lookup that takes the chain family into
account:

1. **Tier 2 - chain-specific** matchers run first. They exist only where a chain's
   error has *different* retryability from the generic pattern (e.g. Solana `-32009`
   vs `-32007`, Bitcoin warmup, Starknet class errors).
2. **Tier 1 - generic semantic** matchers are the fallback. They are split by
   transport (`jsonrpc` / `rest` / `grpc`), so an EVM chain never evaluates gRPC
   matchers, and the reverse.

Connection-level failures (timeouts, refused, reset, context cancellation) are
detected before either tier and always take precedence. Anything unmatched becomes
`UNKNOWN_ERROR` (code `0`, retryable).

### REST status codes

A REST node has no error object, so the router reads the HTTP status instead: **every
status outside 2xx is a node error**. The body still reaches the caller unchanged, and it
carries `router-identified-node-error` only when it is a JSON object or array, never on a
401, 402 or 403. The REST rules run specific-to-general. A body that names what went
wrong is matched first, whatever the status, except that a read's 401, 402 or 403 is
decided by its status alone; the status is the fallback. *Counts against the node* means
the reply is evidence that the node is broken: it is marked unhealthy and advances the
node's consecutive-failure count (see [`--bench-after`](cli.md)).

The table is how the reply to a read is read. A write is never sent again, so the
retry column does not apply to it; what a write's reply means for the transaction is in
[What the caller gets on REST](../configuration/failover/backup.md#on-rest). Where a
write's code differs from a read's, the row says so.

These are the rules of routers built after v1.8.0. Up to v1.8.0, a REST 409 is
`CHAIN_TX_ALREADY_KNOWN` and not retried, a 407, 426 or 451 is `NODE_ACCESS_DENIED`, a body
phrase can decide a 401, 402 or 403, a 404 on a path the spec does not list is retried
while a 401, 402, 403, 407, 426 or 451 there ends the request, any other 4xx is
`UNKNOWN_ERROR`, every node error carries `router-identified-node-error`, and a request
follows any redirect, a write's included.

| Reply | Code | Retried on another node? | Counts against the node? |
| --- | --- | --- | --- |
| Body says `endpoint not found`, `route not found` or `path not found`, any status | `NODE_ENDPOINT_NOT_FOUND` (2009) | Yes | No |
| Body says `method not allowed`, any status | `NODE_METHOD_NOT_ALLOWED` (2010) | Yes | No |
| Body says the block is beyond the node's head (`larger than the current largest block`, `requested block height is bigger then the chain length`, or a 400 with `unknown block`) | `CHAIN_BLOCK_NOT_FOUND` (3201) | Yes | No |
| 500 with `is not available, lowest height` (Cosmos, pruned height) | `CHAIN_STATE_PRUNED` (3204) | Yes | No |
| 500 with `unable to retrieve header and parent` (Substrate sidecar, unknown block) | `CHAIN_BLOCK_NOT_FOUND` (3201) | Yes | No |
| 500 with `transaction not found` (MultiversX) | `CHAIN_TX_NOT_FOUND` (3202) | Yes | No |
| 500 with `decoding bech32 failed` (Cosmos, malformed address) | `USER_INVALID_PARAMS` (4003) | No | No |
| **404** | `NODE_DATA_NOT_HELD` (2017) | **Yes** | No |
| **401, 402, 403**, whatever the body | `NODE_ACCESS_DENIED` (2018) | **Yes** | No |
| 407, 426, 451 | `NODE_UNRECOGNIZED_ERROR` (2020); on a write, `NODE_ACCESS_DENIED` (2018) | Yes | No |
| 405 | `NODE_METHOD_NOT_ALLOWED` (2010) | Yes | No |
| 501 | `NODE_UNIMPLEMENTED` (2008) | Yes | No |
| 410 | `CHAIN_STATE_PRUNED` (3204) | Yes | No |
| 429 | `NODE_RATE_LIMITED` (2005) | Yes, and the node is held off | No |
| 408, 503 | `NODE_SERVICE_UNAVAILABLE` (2006) | Yes | Yes |
| 500, any other body | `NODE_INTERNAL_ERROR` (2003) | Yes | Yes |
| 502 | `NODE_BAD_GATEWAY` (2015) | Yes | Yes |
| 504, 522, 524 | `NODE_GATEWAY_TIMEOUT` (2014) | Yes | Yes |
| 520, 521, 523, 525, 526, 527, 530 | `NODE_SERVER_ERROR` (2004) | Yes | Yes |
| 409 | `NODE_UNRECOGNIZED_ERROR` (2020); on a write, `CHAIN_TX_ALREADY_KNOWN` (3007) | Yes | No |
| 400, 406, 411, 412, 414, 415, 416, 417, 428, 431 | `USER_INVALID_REQUEST` (4002) | No | No |
| 422 | `USER_INVALID_PARAMS` (4003) | No | No |
| 413 | `USER_REQUEST_TOO_LARGE` (4006) | No | No |
| Any other 5xx (505-511, 528, 529, 531-599) | `NODE_UNLISTED_SERVER_ERROR` (2022) | Yes | Yes |
| Any other 4xx (418, 421, ...), or a reply no rule above reads | `NODE_UNRECOGNIZED_ERROR` (2020); on a write, `UNKNOWN_ERROR` (0) | Yes | No |
| 3xx | A read follows a redirect within the node url's own site (see [Redirects](#redirects)). One it does not follow ends the attempt with no answer: `NODE_URL_REFUSED` (2021) | Yes | Yes, once another node answered the same request |
| 2xx whose body is not valid JSON, on a chain that declares `plain_text` (see [A 2xx that is not JSON](#a-2xx-that-is-not-json)) | `NODE_BAD_GATEWAY` (2015) | Yes | Yes, once another node answered the same request |

**A REST 404 is retried.** A plain 404 means "not here": the node does not hold the
data, has not seen it yet, or a gateway in front of it does not route the path. Another
node may answer, so the router tries one, as it does for a JSON-RPC block-not-found or
transaction-not-found. The node that answered 404 is not scored. The reply then
carries a `Router-Retries` header counting the extra attempt (see
[Response headers](../api/directives.md#response-headers)). A 404 whose body names a
missing endpoint, route or path is a route refusal instead, `NODE_ENDPOINT_NOT_FOUND`.
Since v1.6.0 that is also retried on another node, under the
[node-refusal rule](#retry-cu-and-caching). Before v1.6.0 it was terminal.

**On a path the chain's spec does not list, a 404, 405 or 501 ends a read at the first
node.** Every node is expected to give that answer for a path the chain does not define,
so asking another one costs a call and changes nothing. Any other reply to such a read
asks another node, a 401, 402 or 403 included. A broadcast the spec does not list goes to
one node at a time, not to several at once. A 404 or a 5xx there asks another node, and a
401, 402, 403, 405, 407, 426, 451 or 501 ends it at the first node.

**A REST 401, 402 or 403 is retried.** These are the endpoint refusing the router
itself: its credentials, its plan or quota, a WAF or IP rule. On a read the status
decides, whatever the body says, because a refusal page can carry any text, a route
phrase included. Each provider has its own credentials and rules, so another provider
can serve the same request. The router tries one and does not blame the refusing node.
A 407, 426 or 451 (a proxy that wants credentials, a protocol the node will not speak, a
region it will not serve) is retried the same way on a read, as
`NODE_UNRECOGNIZED_ERROR`: it says this node cannot serve the request, not that it
refuses the router's key. On JSON-RPC and gRPC a 401 named in the error message stays
`NODE_UNAUTHORIZED`, which since v1.6.0 is retried the same way.

**A bare 409, any other 4xx, and a reply no rule reads are retried without blame** on a
read, as `NODE_UNRECOGNIZED_ERROR`. The router cannot tell whether the request or this
node is at fault, so it asks another node and does not count the reply against this
one.

A 500 is read as the caller's answer only when its body is one of the forms listed
above. Any other 500 stays `NODE_INTERNAL_ERROR` and counts against the node, so a
broken node that answers 500 with an empty or HTML body is still taken out of rotation.

These retries are for reads. A write goes to several nodes at once and is never sent
again, even when every node it went to was rate limited: a gateway can throttle after it
has passed the write on, so a 429 does not prove the write did not run. A node that
accepts it answers the caller, whatever the others replied.

#### Redirects

A REST read follows a redirect only to the node url's own host or a subdomain of it,
http to https but never back, up to ten hops. Each hop carries the url's auth headers
and its `auth-query`. A read sent with a method other than `GET` or `HEAD`, such as
Tron's `POST` reads, follows a 307 or 308 only, which send it again with its method and
body. A redirect anywhere else is not followed, so the url's credentials never leave its
site: the attempt ends with no answer (`NODE_URL_REFUSED`), and when no node answers, the
caller gets the router's `502`. A url's checks (at startup, on re-verification and in
`smartrouter health`) and its block polls follow the same rule, so a url that redirects
off its site fails its checks too.

A REST write follows a redirect only when it is a 307 or 308 to the node url's own host or
a subdomain of it, on the same terms (http to https, never back, up to ten hops). Those
resend the identical method and body, so the node they point to answers for the write. A
write never follows a 301, 302 or 303, which would turn it into a `GET` without its body,
nor a redirect to another site. The node that sent such a redirect had the write and may
have run it, so when no node accepts the write, the caller gets the router's `500` with
`OUTCOME_UNKNOWN`, not a `502`. What the write's reply means is in
[What the caller gets on REST](../configuration/failover/backup.md#on-rest).

#### A 2xx that is not JSON

Any 2xx body is the node's answer, unless the chain's spec opts in by declaring
`plain_text` in its `errors` section. Only the specs bundled in the router's image opt a
chain in: a spec the router loads from another source does not. On such a chain, a read's 2xx whose body is not
valid JSON (an HTML page, plain text, an empty body) is not the node's answer:
`NODE_BAD_GATEWAY`, and another node is asked. The methods the list names keep any body
as their answer. A 204, a 205 and a reply to a `HEAD` are never read this way, because
they have no body by design. A chain whose spec declares nothing keeps every 2xx body as
its answer.

A redirect not followed and a 2xx that is not JSON count against the node's
consecutive-failure count only once another node answered the same request.

### Retry, CU, and caching

`retryable` is the main signal. A `retryable: No` classification stops retries on
**every** terminal error. Whether the node is *blamed* for the error is a separate
question, read from the code's sub-category. Four groups have their own behaviour:

- **Node refusals** (`NODE_METHOD_NOT_FOUND`, `NODE_METHOD_NOT_SUPPORTED`,
  `NODE_UNIMPLEMENTED`, `NODE_ENDPOINT_NOT_FOUND`, `NODE_METHOD_NOT_ALLOWED`,
  `NODE_UNAUTHORIZED`, `NODE_ACCESS_DENIED`) are a node's claim about itself: the
  methods it serves, the routes it knows, the credentials it was given. Another node
  may answer, so the router **retries on another node**. The refusing node is neither
  marked unhealthy nor scored. A refusal that every node shares costs up to the retry
  limit in upstream calls, and the caller gets the first refusal. If a node returns a
  non-retryable error instead, such as a revert, the caller gets that error. A
  refusal of a method the chain spec does not list is final at the first node, because
  every node is expected to refuse it. `NODE_LIMIT_EXCEEDED` is the exception and stays
  terminal, because the limit is usually one that every node shares. Before v1.6.0,
  codes 2001, 2008, 2009, 2010 and 2016 were terminal, and the first four also cost
  zero CU and had their response cached. No code carries that zero-CU carve-out any
  more.
- **Data not held** (`NODE_DATA_NOT_HELD`, `NODE_RESOURCE_NOT_FOUND`,
  `NODE_RESOURCE_UNAVAILABLE`, the `CHAIN_*` state and data codes 3201–3206, and the
  Solana, Starknet and NEAR codes 3303, 3309, 3311, 3331, 3332, 3360 and 3361) is a
  node answering truthfully that it does not have the data. Retried, so another node
  in the same pool can answer. A retry does not add `archive`; see
  [Retry](../configuration/failover/retry.md#whats-retryable). The
  node that answered is not scored: a client polling for an unmined transaction gets
  not-found from every node, and scoring it would mark the whole fleet down for a
  question none of them could answer.
- **Rate limit** (`NODE_RATE_LIMITED`) → back off without marking the endpoint
  unhealthy (it is busy, not broken).
- **User-input errors** (`USER_*`) are non-retryable but charge **normal CU**. The
  response is not cached, because the next request from the same client may be valid,
  so the node still does real work.

---

## Layer A - Protocol errors (`PROTOCOL_*`, 1000–1999)

Category: **Internal**. The router itself raises these errors, not nodes or
chains.

| Code | Name | Description | Retryable |
| --- | --- | --- | --- |
| 1001 | `PROTOCOL_CONNECTION_TIMEOUT` | Network operation timed out connecting to node | Yes |
| 1002 | `PROTOCOL_CONNECTION_REFUSED` | Node connection refused | Yes |
| 1003 | `PROTOCOL_DNS_FAILURE` | DNS resolution failed | Yes |
| 1004 | `PROTOCOL_TLS_MISMATCH` | HTTP/HTTPS protocol mismatch on one endpoint; another is tried, and each mismatch counts toward benching the misconfigured one (see [`--bench-after`](cli.md)) | Yes |
| 1005 | `PROTOCOL_CONNECTION_RESET` | Connection reset by peer | Yes |
| 1006 | `PROTOCOL_CONNECTION_CLOSED` | Connection closed (EOF) | Yes |
| 1007 | `PROTOCOL_CONTEXT_DEADLINE` | Context deadline expired before the relay completed | Yes |
| 1008 | `PROTOCOL_CONTEXT_CANCELED` | Request context canceled (client disconnect or relay race resolved) | No |
| 1009 | `PROTOCOL_NETWORK_UNREACHABLE` | Network or host unreachable (no route) | Yes |
| 1010 | `PROTOCOL_NO_PROVIDERS` | No nodes/pairings available | No |
| 1011 | `PROTOCOL_ALL_ENDPOINTS_DISABLED` | All node endpoints disabled | No |
| 1012 | `PROTOCOL_PROVIDER_UNAVAILABLE` | The router could not deliver a gRPC call to the upstream: no stream was opened, for example after a failed TLS handshake or when the node's name resolves to no address. Also logged when a request pinned with `router-select-provider` cannot be served by that upstream. A node's own gRPC UNAVAILABLE is `NODE_SERVICE_UNAVAILABLE` (2006) | Yes |
| 1013 | `PROTOCOL_PROVIDER_ABORTED` | Reserved; not produced by Smart Router. A node's gRPC ABORTED is `NODE_ABORTED` (2019) | Yes |
| 1014 | `PROTOCOL_PROVIDER_DATA_LOSS` | Reserved; not produced by Smart Router. A node's gRPC DATA_LOSS is `NODE_INTERNAL_ERROR` (2003) | Yes |
| 1015 | `PROTOCOL_INSUFFICIENT_PROVIDERS` | Insufficient providers available for addon or cross-validation | No |
| 1020 | `PROTOCOL_RATE_LIMITED` | Router-side rate limit exceeded | No |
| 1021 | `PROTOCOL_MAX_CU_EXCEEDED` | Maximum compute units exceeded for session | No |
| 1022 | `PROTOCOL_BATCH_SIZE_EXCEEDED` | Batch request size exceeded limit | No |
| 1023 | `PROTOCOL_CU_MISMATCH` | CU accounting inconsistency or security violation | No |
| 1030 | `PROTOCOL_SESSION_NOT_FOUND` | Session does not exist | No |
| 1031 | `PROTOCOL_EPOCH_MISMATCH` | Epoch mismatch or too old | No |
| 1032 | `PROTOCOL_CONSUMER_BLOCKED` | Consumer is blocklisted | No |
| 1033 | `PROTOCOL_CONSUMER_NOT_REGISTERED` | Consumer not registered | No |
| 1034 | `PROTOCOL_RELAY_NUMBER_MISMATCH` | Relay number mismatch | No |
| 1035 | `PROTOCOL_SESSION_OUT_OF_SYNC` | Session out of sync | No |
| 1036 | `PROTOCOL_INVALID_RELAY_REQUEST` | Relay request validation failed (wrong provider/specID/chainID/seen block/content hash) | No |
| 1037 | `PROTOCOL_REQUEST_BLOCK_MISMATCH` | Block height mismatch between consumer request and provider state | Yes |
| 1038 | `PROTOCOL_SESSION_ACCOUNTING_FAILED` | Session accounting (OnSessionDone/OnSessionFailure) failed | No |
| 1039 | `PROTOCOL_SUBSCRIPTION_CLEANUP_FAILED` | Subscription consumer removal (RemoveConsumer) failed | No |
| 1040 | `PROTOCOL_FINALIZATION_ERROR` | Node finalization data incorrect | Yes |
| 1041 | `PROTOCOL_CONSISTENCY_ERROR` | Response consistency validation failed | Yes |
| 1042 | `PROTOCOL_HASH_CONSENSUS_ERROR` | Conflicting response hashes detected | Yes |
| 1043 | `PROTOCOL_NO_RESPONSE_TIMEOUT` | Relay race timeout - no node returned within the deadline | Yes |
| 1044 | `PROTOCOL_RELAY_PROCESSING_FAILED` | Relay response processing failed on consumer side | Yes |
| 1050 | `PROTOCOL_SUBSCRIPTION_NOT_FOUND` | Subscription not found | No |
| 1051 | `PROTOCOL_SUBSCRIPTION_INIT_FAILED` | Failed to initialize subscription | No |
| 1052 | `PROTOCOL_WEBSOCKET_IDLE_TIMEOUT` | WebSocket idle timeout | No |
| 1053 | `PROTOCOL_SUBSCRIPTION_ALREADY_EXISTS` | Subscription already exists for this consumer/key | No |

---

## Layer B - Node errors (`NODE_*`, 2000–2999)

Category: **External**. The blockchain node itself returns these errors (they are not
execution or state errors). "Standard code" is the protocol-level code that the
matcher looks for.

| Code | Name | Description | Retryable | Standard code |
| --- | --- | --- | --- | --- |
| 2001 | `NODE_METHOD_NOT_FOUND` | Node reports the method is not on its surface; another node may serve it | Yes | JSON-RPC -32601 |
| 2002 | `NODE_METHOD_NOT_SUPPORTED` | Method exists but is disabled on this node; retryable on a different node | Yes | JSON-RPC -32004 |
| 2003 | `NODE_INTERNAL_ERROR` | Internal node error | Yes | JSON-RPC -32603 |
| 2004 | `NODE_SERVER_ERROR` | Generic server error | Yes | JSON-RPC -32000 |
| 2005 | `NODE_RATE_LIMITED` | Rate limited by node | Yes | HTTP 429 |
| 2006 | `NODE_SERVICE_UNAVAILABLE` | Node temporarily unavailable | Yes | HTTP 503 |
| 2007 | `NODE_SYNCING` | Node is syncing/catching up | Yes | message match |
| 2008 | `NODE_UNIMPLEMENTED` | Method not implemented on this node; another node may serve it | Yes | gRPC 12, HTTP 501 |
| 2009 | `NODE_ENDPOINT_NOT_FOUND` | This node's front end does not route the path; another node may serve it | Yes | REST body says `endpoint not found`, `route not found` or `path not found`; a 404 named in a JSON-RPC or gRPC error message. A REST HTTP 404 is 2017 |
| 2010 | `NODE_METHOD_NOT_ALLOWED` | HTTP method not allowed by this node; another node may serve it | Yes | HTTP 405, or body says `method not allowed` |
| 2011 | `NODE_LIMIT_EXCEEDED` | Request exceeds node limit (e.g. `eth_getLogs` range) | No | JSON-RPC -32005 |
| 2012 | `NODE_RESOURCE_NOT_FOUND` | Resource not found at node level | Yes | JSON-RPC -32001 |
| 2013 | `NODE_RESOURCE_UNAVAILABLE` | Resource exists but unavailable | Yes | JSON-RPC -32002 |
| 2014 | `NODE_GATEWAY_TIMEOUT` | Gateway timeout from node | Yes | HTTP 504 |
| 2015 | `NODE_BAD_GATEWAY` | Bad gateway from node | Yes | HTTP 502 |
| 2016 | `NODE_UNAUTHORIZED` | Upstream rejected the router's credentials on JSON-RPC or gRPC; another node's credentials may work | Yes | HTTP 401 on JSON-RPC and gRPC. A REST HTTP 401 is 2018 |
| 2017 | `NODE_DATA_NOT_HELD` | Node does not hold the requested data: pruned, not seen yet, or never existed | Yes | REST HTTP 404; gRPC 5 (`NOT_FOUND`), gRPC 11 (`OUT_OF_RANGE`) |
| 2018 | `NODE_ACCESS_DENIED` | Endpoint refused the router itself: credentials, plan or quota, WAF or IP rule; another node may serve it | Yes | REST HTTP 401, 402, 403 (and 407, 426, 451 on a write) |
| 2019 | `NODE_ABORTED` | Node aborted the operation. Sent by Sui for a submitted transaction that its validators rejected or dropped, and by CometBFT's `broadcast_tx_commit` for a transaction that passed `CheckTx` but was not committed within the node's timeout. The transaction may still land; whether to submit again is the client's call | No | gRPC 10 (`ABORTED`); Tendermint RPC -32603 `timed out waiting for tx to be included in a block` |
| 2020 | `NODE_UNRECOGNIZED_ERROR` | Node answered with an error the router has no rule for: on GraphQL, an error with no code or an unknown code inside a 200, or a 4xx no rule names; on a REST read, a bare 409, a 407, 426 or 451, any other 4xx and any reply no rule reads; a Tron servlet error no Tron rule names. Another node may serve it, and the node that answered is not blamed | Yes | GraphQL and REST statuses no rule names |
| 2021 | `NODE_URL_REFUSED` | The node url does not serve the interface as configured: an HTTP 404 or 405, or a redirect, on GraphQL's one url; a REST redirect the router does not follow | Yes | HTTP 3xx; GraphQL HTTP 404, 405 |
| 2022 | `NODE_UNLISTED_SERVER_ERROR` | HTTP 5xx that no status rule names (REST) | Yes | REST HTTP 505-511, 528, 529, 531-599 |
| 2101 | `NODE_BITCOIN_WARMUP` | Node still warming up (Bitcoin -28) | Yes | - |
| 2102 | `NODE_BITCOIN_INITIAL_DOWNLOAD` | Node in initial block download (Bitcoin -10) | Yes | - |
| 2103 | `NODE_BITCOIN_NOT_CONNECTED` | Node has no peers (Bitcoin -9) | Yes | - |
| 2150 | `NODE_SOLANA_UNHEALTHY` | Solana node behind/unhealthy (-32005) | Yes | - |

Codes 2001, 2002, 2008, 2009, 2010, 2016 and 2018 are **node refusals**, and 2012,
2013 and 2017 are **data not held**. Both groups are retried on another node without
blaming the node that answered; see [Retry, CU, and caching](#retry-cu-and-caching).
Code 2020 is retried without blame too.
The refusals 2001, 2008, 2009, 2010 and 2016 were terminal before v1.6.0. On REST, the
status-to-code map is in [REST status codes](#rest-status-codes).

---

## Layer C - Blockchain errors (`CHAIN_*`, 3000–3999)

Category: **External**. These errors come from the blockchain execution and state
layer: transaction failures, state queries, and similar. Tier-2 (chain-specific) codes
exist only where retryability differs from the generic pattern.

### Transaction errors (3000–3099)

| Code | Name | Description | Retryable | Chains |
| --- | --- | --- | --- | --- |
| 3001 | `CHAIN_NONCE_TOO_LOW` | Nonce/sequence too low | No | EVM, Cosmos, Starknet, XRP, NEAR |
| 3002 | `CHAIN_NONCE_TOO_HIGH` | Nonce too high | No | EVM, XRP |
| 3003 | `CHAIN_INSUFFICIENT_FUNDS` | Insufficient funds for transfer/gas | No | Universal |
| 3004 | `CHAIN_GAS_TOO_LOW` | Intrinsic gas too low | No | EVM |
| 3005 | `CHAIN_GAS_LIMIT_EXCEEDED` | Exceeds block gas limit | No | EVM |
| 3006 | `CHAIN_TX_UNDERPRICED` | Transaction gas price too low | No | EVM |
| 3007 | `CHAIN_TX_ALREADY_KNOWN` | Transaction already in mempool | No | EVM, Starknet, XRP, Cosmos |
| 3008 | `CHAIN_TX_REPLACEMENT_UNDERPRICED` | Replacement tx gas too low | No | EVM |
| 3009 | `CHAIN_MEMPOOL_FULL` | Mempool/tx pool is full | No | EVM, Cosmos |
| 3010 | `CHAIN_TX_TOO_LARGE` | Transaction exceeds size limit | No | EVM, Solana, Cosmos |
| 3011 | `CHAIN_MAX_FEE_BELOW_BASE` | Max fee per gas below base fee | No | EVM (EIP-1559) |
| 3012 | `CHAIN_INVALID_SEQUENCE` | Invalid sequence (Cosmos nonce equivalent) | No | Cosmos |
| 3013 | `CHAIN_INSUFFICIENT_FEE` | Insufficient fee | No | Cosmos |
| 3014 | `CHAIN_TX_REJECTED` | Transaction rejected by network rules | No | Universal |
| 3015 | `CHAIN_DOUBLE_SPEND` | Double spend / UTXO already spent | No | Bitcoin/UTXO |
| 3016 | `CHAIN_INVALID_SIGNATURE` | Invalid transaction signature | No | Universal |

### Execution errors (3100–3199)

| Code | Name | Description | Retryable | Chains |
| --- | --- | --- | --- | --- |
| 3101 | `CHAIN_EXECUTION_REVERTED` | Smart contract execution reverted | No | EVM, Starknet, NEAR, TON |
| 3102 | `CHAIN_OUT_OF_GAS` | Out of gas during execution | No | EVM, Cosmos, TON |
| 3103 | `CHAIN_STACK_OVERFLOW` | Stack limit reached | No | EVM, TON |
| 3104 | `CHAIN_INVALID_OPCODE` | Invalid opcode encountered | No | EVM, TON |
| 3105 | `CHAIN_WRITE_PROTECTION` | Write in STATICCALL context | No | EVM |
| 3106 | `CHAIN_CONTRACT_SIZE_EXCEEDED` | Contract bytecode exceeds 24KB EIP-170 limit | No | EVM |
| 3107 | `CHAIN_ACCOUNT_NOT_FOUND` | Account/contract does not exist | No | Cosmos |
| 3108 | `CHAIN_ZKEVM_OUT_OF_COUNTERS` | Polygon zkEVM prover exceeded circuit counter budget | No | EVM (Polygon zkEVM) |

### State / data errors (3200–3299)

| Code | Name | Description | Retryable | Chains |
| --- | --- | --- | --- | --- |
| 3201 | `CHAIN_BLOCK_NOT_FOUND` | Block not found | Yes | Universal |
| 3202 | `CHAIN_TX_NOT_FOUND` | Transaction not found | Yes | Universal |
| 3203 | `CHAIN_RECEIPT_NOT_FOUND` | Transaction receipt not found | Yes | EVM (Cosmos-EVM variant) |
| 3204 | `CHAIN_STATE_PRUNED` | State pruned/missing trie node | Yes | EVM |
| 3205 | `CHAIN_DATA_NOT_AVAILABLE` | Historical data not available | Yes | Universal |
| 3206 | `CHAIN_BLOCK_TOO_OLD` | Block results only for recent blocks | Yes | Cosmos |
| 3207 | `CHAIN_LOG_RESPONSE_TOO_LARGE` | Log query returned too many results | No | EVM |

Chain-specific Tier-2 ranges also exist for **Solana** (3300–3319), **Starknet**
(3320–3339), **Bitcoin/UTXO** (3340–3359), and **NEAR** (3360–3379). See the
[registry source](https://github.com/Magma-Devs/smart-router/blob/main/protocol/common/error_codes.go)
for the full list. Most are non-retryable. The retryable exceptions are the Solana
`CHAIN_SOLANA_LEDGER_JUMP`, `CHAIN_SOLANA_BLOCK_STATUS_UNAVAILABLE`, and
`CHAIN_SOLANA_MIN_CONTEXT_SLOT_NOT_REACHED`; the Starknet `CHAIN_STARKNET_BLOCK_NOT_FOUND`,
`CHAIN_STARKNET_TX_HASH_NOT_FOUND`, and `CHAIN_STARKNET_UNEXPECTED_ERROR`; and the NEAR
block/chunk garbage-collection codes (`CHAIN_NEAR_UNKNOWN_BLOCK`, `CHAIN_NEAR_UNKNOWN_CHUNK`,
`CHAIN_NEAR_NOT_SYNCED_YET`).

---

## Layer D - User errors (`USER_*`, 4000–4999)

Category: **External**. These are malformed or invalid client requests. They are
classified by the nature of the error, whether the router catches it before forwarding or the
node returns it. All are non-retryable, and all charge **normal CU** (responses are not
cached).

| Code | Name | Description | Retryable | Standard code |
| --- | --- | --- | --- | --- |
| 4001 | `USER_PARSE_ERROR` | Invalid JSON in request | No | JSON-RPC -32700 |
| 4002 | `USER_INVALID_REQUEST` | Not a valid JSON-RPC/REST/gRPC object. Also returned by the router, before any node is called, for a JSON-RPC batch carrying an XRP Ledger `submit` or `submit_multisigned` (see [XRP Ledger submit verdicts](#xrp-ledger-submit-verdicts)) | No | JSON-RPC -32600 |
| 4003 | `USER_INVALID_PARAMS` | Invalid method parameters | No | JSON-RPC -32602 |
| 4004 | `USER_INVALID_BLOCK_FORMAT` | Invalid block number format (e.g. non-hex) | No | message match |
| 4005 | `USER_INVALID_ADDRESS` | Invalid address format | No | message match |
| 4006 | `USER_REQUEST_TOO_LARGE` | Request body exceeds size limit | No | HTTP 413 |
| 4007 | `USER_INVALID_HEX` | Invalid hex encoding | No | message match |

---

## XRP Ledger submit verdicts

An XRP Ledger node reports the outcome of a transaction inside an ordinary HTTP 200
result, not in a JSON-RPC `error` object. So on a `submit` or `submit_multisigned`
reply, the router reads `result.engine_result` (and `result.error` when the call
itself failed) and classifies both:

| Reply | Treated as | Example codes |
| --- | --- | --- |
| `tesSUCCESS`, `terQUEUED` | Success | - |
| `tec*` (applied, fee claimed) | Success: the transaction's final outcome, not a refusal | - |
| `tef*`, `tem*`, `tel*`, other `ter*` | Node error | `CHAIN_NONCE_TOO_LOW` (`tefPAST_SEQ`), `CHAIN_TX_ALREADY_KNOWN` (`tefALREADY`), `CHAIN_NONCE_TOO_HIGH` (`terPRE_SEQ`), `CHAIN_TX_REJECTED` (the rest) |
| A catalogued API error beside `"status":"error"` | Node error | `NODE_SYNCING` (`noNetwork`, `notSynced`), `NODE_SERVICE_UNAVAILABLE` (`amendmentBlocked`), `NODE_RATE_LIMITED` (`tooBusy`, `slowDown`), `NODE_INTERNAL_ERROR` (`internal*`), `USER_INVALID_PARAMS` (`invalidTransaction`, `notSupported`, …) |

This matters for writes. A transaction submission is broadcast to every upstream,
and the caller gets the first success. If the router read a rejection as a success,
it would end that broadcast early. A node that already had the transaction through
peer gossip could answer `tefPAST_SEQ` before the node that applied it answered
`tesSUCCESS`. The caller would then be told that a validated payment had failed.

These replies carry `router-identified-node-error: true` (see
[Response headers](../api/directives.md#response-headers)). A ledger verdict is
non-retryable and is **not** charged against the answering node's availability,
because the node reported the truth. An API error about the node's own state, such
as `noNetwork`, is charged against it.

Every other XRPL method keeps the envelope rule: an engine result in any other reply,
such as the one `simulate` returns, is the answer the caller asked for. A batch that
carries a submit is refused with `USER_INVALID_REQUEST` before any node is called.
The reason is that a batch is classified by its envelopes alone, so a rejection
inside one would again read as a success.

---

## Cosmos broadcast refusals

A Cosmos node refuses a transaction broadcast with HTTP 200 and says so in
`tx_response.code`, where `0` means it took the transaction. So on a REST
`POST /cosmos/tx/v1beta1/txs` reply, the router reads `tx_response.code` and
`tx_response.codespace` and classifies the refusal by them, whether or not the reply
has a `raw_log`:

| Refusal (`codespace` / `code`) | Code |
| --- | --- |
| `sdk` / 32 (account sequence mismatch) | `CHAIN_INVALID_SEQUENCE` |
| `sdk` / 19 (transaction already in the mempool) | `CHAIN_TX_ALREADY_KNOWN` |
| `sdk` / 13 (insufficient fee) | `CHAIN_INSUFFICIENT_FEE` |
| `sdk` / 5 (insufficient funds) | `CHAIN_INSUFFICIENT_FUNDS` |
| `sdk` / 4 (signature verification failed) | `CHAIN_INVALID_SIGNATURE` |
| `sdk` / 9 (unknown signer account) | `CHAIN_ACCOUNT_NOT_FOUND` |
| `sdk` / 11 (out of gas) | `CHAIN_OUT_OF_GAS` |
| `sdk` / 20 (mempool is full) | `CHAIN_MEMPOOL_FULL` |
| `sdk` / 21 (transaction too large) | `CHAIN_TX_TOO_LARGE` |
| Any other code, or a module's own codespace | `CHAIN_TX_REJECTED` |

A reply with a block `height` above `0` (`BROADCAST_MODE_BLOCK`, served before Cosmos SDK
v0.47) is not a refusal, whatever its `code`: the transaction ran, and the code is its outcome.

As on the XRP Ledger, this matters for writes. A broadcast goes to every upstream and
the caller gets the first acceptance, so a refusal that arrives first, such as one
from a node that already has the transaction, does not end the broadcast. When every
node refuses, the caller gets the first refusal unchanged, with HTTP 200 and
`router-identified-node-error: true` (see
[Response headers](../api/directives.md#response-headers)). A refusal is
non-retryable and is **not** charged against the node that sent it: it is about the
transaction or the chain, not the node's health. On REST, a refusal such as an account
sequence mismatch that comes back while another node's copy may have run (that node
answered a `5xx`, a `429` or a `409`, for example, or never answered) gives the caller
`OUTCOME_UNKNOWN` instead, because that copy may hold the transaction. A node that answers it already holds
the transaction (code 19) is passed back as before, even beside another node's `5xx`. See
[What the caller gets on REST](../configuration/failover/backup.md#on-rest). This is so on
routers built after v1.8.0.

Tendermint RPC `broadcast_tx_sync` and `broadcast_tx_commit` (its `check_tx`), and gRPC
`BroadcastTx`, are read the same way, with the same codes. Only these broadcasts are read this
way. A transaction read back later, such as `GET /cosmos/tx/v1beta1/txs/{hash}`, is an ordinary
answer even when its `code` is not `0`, and so is a `broadcast_tx_commit` whose `tx_result`
failed: that transaction ran.

---

## Chain families

Tier-2 classification is based on a chain's **family**. An unregistered chain id
resolves to the `Unknown` sentinel. Tier-2 lookups then miss on purpose, and
classification falls through to the transport-scoped Tier-1 matchers.

| Family | Example chain ids |
| --- | --- |
| `EVM` | ETH1, SEP1, HOL1, ARBITRUM, POLYGON, BASE, OPTM, AVAX, BSC, BLAST, FTM250, SONIC, … |
| `Solana` | SOLANA, SOLANAT, KOII, KOIIT |
| `Bitcoin` | BTC, BTCT, LTC, LTCT, DOGE, DOGET, BCH, BCHT |
| `CosmosSDK` | COSMOSHUB, LAVA, LAV1, AXELAR, EVMOS, OSMOSIS, JUN1, CELESTIA, … |
| `Starknet` | STRK, STRKS |
| `Aptos` | APT1 |
| `Sui` | SUIT |
| `NEAR` | NEAR, NEART |
| `XRP` | XRP, XRPT |
| `Stellar` | XLM, XLMT |
| `TON` | TON, TONT |
| `Tron` | TRX, TRXT |
| `Cardano` | CARDANO, CARDANOT |
| `Unknown` | sentinel - Tier-2 misses, falls through to Tier-1 |
