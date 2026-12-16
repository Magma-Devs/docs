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

!!! info "A node's error reaches your client unchanged"
    Smart Router is a transparent hop. When a node answers with an error, your client
    receives that **original** error: the same JSON-RPC / HTTP / gRPC error you would get
    from the node directly. The router only removes secrets, such as an API key, from it.
    On gRPC that is the status code, the message and the status details, and on
    `PERMISSION_DENIED`, `UNAUTHENTICATED` and `RESOURCE_EXHAUSTED` the router also masks
    its own account in the details. Router error
    codes appear in the router's **logs** and in the
    [`smartrouter_errors_total`](metrics.md#classified-errors-smartrouter_errors_)
    metric. Use this page to read those logs and metrics. The router writes a reply
    itself only in a few cases: a request it refuses, a write whose outcome is unknown,
    and a request no node answered. On JSON-RPC and Tendermint RPC, over `POST` or
    WebSocket, the reply to a read no node answered carries the code as `router_error_code` and
    `router_error_name`. These pages list the replies the router writes:
    [JSON-RPC](../interfaces/jsonrpc.md#replies-the-router-writes),
    [REST](../interfaces/rest.md#replies-the-router-writes),
    [gRPC](../interfaces/grpc.md#replies-the-router-writes),
    [Tendermint RPC](../interfaces/tendermintrpc.md#replies-the-router-writes),
    [GraphQL](../interfaces/graphql.md#replies-the-router-writes).

The router's own codes, with their names and retryable flags, live in
[`protocol/common/error_codes.go`](https://github.com/Magma-Devs/smart-router/blob/main/protocol/common/error_codes.go).
The rules that map a node's reply to a code live in
[`protocol/common/error_classifier.go`](https://github.com/Magma-Devs/smart-router/blob/main/protocol/common/error_classifier.go),
and in each chain's spec: a chain can also name a verdict of its own, defined in its
lava-specs spec (see [Verdicts a chain defines](#verdicts-a-chain-defines)). Logs and
metrics carry either kind by name.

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

For each failed reply, the first match wins:

1. **Connection-level failures** (timeouts, refused, reset, context cancellation) are
   detected first and always take precedence.
2. **Statuses that decide alone**, whatever the reply's body says: an HTTP `429` is
   `NODE_RATE_LIMITED`, and on a REST read a `401`, `402` or `403` is
   `NODE_ACCESS_DENIED`. No chain row can match these statuses.
3. **Router rows that run ahead of a chain's rows:** on XRP, a transaction already in
   the ledger (`tefALREADY`), a busy server (`tooBusy`, `slowDown`) and a refused caller
   (`noPermission`, `forbidden`); on Cosmos SDK chains, a transaction broadcast the node
   refused, read by its code.
4. **The chain's own rows**, from the `errors` section of its spec in
   [lava-specs](https://github.com/Magma-Devs/lava-specs), including the rows it inherits
   from the specs it imports. Each row is written for one or more interfaces, can be
   limited to some methods and to reads or writes, and matches the node's error code,
   its message or details, or the reply's HTTP or gRPC status. It names a code from this
   page or [a verdict the chain defines](#verdicts-a-chain-defines). These rows decide
   only where the [stage](#when-a-chains-rows-decide) lets them.
5. **The router's built-in rows.** **Chain-specific** matchers run first. They exist
   only where a chain's error has *different* retryability from the generic pattern
   (e.g. Solana `-32009` vs `-32007`, Bitcoin warmup, Starknet class errors).
   **Generic semantic** matchers are the fallback. They are split by transport
   (`jsonrpc` / `rest` / `grpc`), so an EVM chain never evaluates gRPC matchers, and
   the reverse.

Anything unmatched becomes `UNKNOWN_ERROR` (code `0`, retryable).

### When a chain's rows decide

[`--spec-error-rows-stage`](cli.md#specs) sets which replies a chain's rows decide. It
is one setting for the whole router, not one per chain:

| Stage | Reads | Writes |
| --- | --- | --- |
| `shadow` (default) | The built-in rows decide. The chain's rows are only counted. | The built-in rows decide. The chain's rows are only counted. |
| `reads` | The chain's rows decide. | The built-in rows decide. The chain's rows are only counted. |
| `all` | The chain's rows decide. | The chain's rows decide. |

At `all`, a chain can also list interfaces in its own `write_rows`, which a chain never
inherits from the specs it imports. On those interfaces, the chain's rows that say a write
landed run right after connection failures, ahead of step 2.
[`smartrouter_spec_write_rows`](metrics.md#classified-errors-smartrouter_errors_) is `1`
where they act.

A chain's rows come from the lava-specs version the router loads with
[`--use-static-spec`](cli.md#specs), pinned to a full commit, as in
`https://github.com/magma-devs/lava-specs/tree/<commit>/`. Pin only a commit that
lava-specs `main` contains. A branch or a tag loads, but its rows are only counted. If the
router loads more than one source, every one must be pinned, or no chain's rows decide.
To change a chain's rows, point `--use-static-spec` at another commit and restart the
router. That is a settings change, not a router release.

!!! note "v1.8.0"
    In v1.8.0, the first release with `--spec-error-rows-stage`, only the rows of the
    lava-specs commit the router's image bundles (`--bundled-spec-dir`, default
    `/smart-router/specs`) decide. Rows from a `--use-static-spec` source are only counted.
    A REST read's `401`, `402` or `403` is read by the built-in rows (step 5), not at step 2.

At every stage the router counts each reply a chain's row reads, in
[`smartrouter_spec_error_rows_hits_total`](metrics.md#classified-errors-smartrouter_errors_),
and each reply on which the chain's rows and the router's chain-specific rows disagree,
in `smartrouter_spec_error_rows_mismatch_total`. A reply that steps 1 to 3 decide is in
neither. The comparison covers chains of the Solana, Bitcoin, NEAR, Starknet, XRP and
Cosmos SDK families. On a chain of any other family, every reply a chain's row reads is
counted as a mismatch of kind `spec_only`, with nothing to compare it with. Move a router
to `reads` only after the mismatch counter has shown none on reads for 7 days, and to
`all` only after it has shown none on writes for 7 days, leaving out those `spec_only`
mismatches. Each window counts one spec version: after moving to another commit, start
it again.

### Verdicts a chain defines

A row can name a verdict of the chain's own instead of a code from this page. Its name is
`CHAIN_<FAMILY>_*` or `NODE_<FAMILY>_*`, where `<FAMILY>` is the chain family in capitals
(`COSMOS` for a Cosmos SDK chain, `ZKEVM` for Polygon zkEVM), and it has **no number**.
Logs and `smartrouter_errors_total` carry its name in `error_name`, like any other code,
with `error_category` `external`. On the router's classified-error log lines its
`error_code` field is `0`, as `UNKNOWN_ERROR`'s is, so tell the two apart by `error_name`.
A name that breaks this rule
fails the router's startup check: the router drops the chain's `errors` section, and the
sections of the specs that import it, and its built-in rows decide for those chains.

The row gives the verdict a **class**, and the class sets its flags:

| Class | Means | Retryable | Counts against the node |
| --- | --- | --- | --- |
| `C2` | The request itself is wrong, and every node would say the same: invalid parameters, a revert, insufficient funds, or a limit the chain software enforces on every node. | No | No |
| `C3` | This node can't serve it, and another may: not found, pruned, behind the block asked for, an operator limit, a version gap, or a method switched off. | Yes | No |
| `C4` | The node is throttling the router. | Yes. The URL is held off for a while. | No |
| `C5` | The node failed: an internal error, unhealthy, or syncing. | Yes | Yes |

Among one chain's rows, the ones it imports included, a name has one class: a name given
two classes makes the router drop the chain's `errors` section at startup. A chain can
still give a name another class than a spec it imports does, by replacing or disabling the
imported rows that carry the name, or by importing none (`"inherit": false`). So the same
`error_name` can carry a different `retryable` value per `chain_id`. Group by `chain_id`
when you read `retryable` for these names.

As with every code, the node's own error still reaches your client unchanged.

### REST status codes

How the router reads each HTTP status from a REST node, which statuses it retries and which
count against the node, is on the [REST](../interfaces/rest.md) page.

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
  terminal, because the limit is usually one that every node shares. No code is charged
  zero CU.
- **Data not held** (`NODE_DATA_NOT_HELD`, `NODE_RESOURCE_NOT_FOUND`,
  `NODE_RESOURCE_UNAVAILABLE`, the `CHAIN_*` state and data codes 3201-3206, and the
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

## Layer A - Protocol errors (`PROTOCOL_*`, 1000-1999) {#layer-a-protocol-errors-protocol_-10001999}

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

## Layer B - Node errors (`NODE_*`, 2000-2999) {#layer-b-node-errors-node_-20002999}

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
On REST, the status-to-code map is on the [REST](../interfaces/rest.md#how-the-router-reads-a-rest-reply) page.

---

## Layer C - Blockchain errors (`CHAIN_*`, 3000-3999) {#layer-c-blockchain-errors-chain_-30003999}

Category: **External**. These errors come from the blockchain execution and state
layer: transaction failures, state queries, and similar. Tier-2 (chain-specific) codes
exist only where retryability differs from the generic pattern.

### Transaction errors (3000-3099) {#transaction-errors-30003099}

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

### Execution errors (3100-3199) {#execution-errors-31003199}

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

### State / data errors (3200-3299) {#state-data-errors-32003299}

| Code | Name | Description | Retryable | Chains |
| --- | --- | --- | --- | --- |
| 3201 | `CHAIN_BLOCK_NOT_FOUND` | Block not found | Yes | Universal |
| 3202 | `CHAIN_TX_NOT_FOUND` | Transaction not found | Yes | Universal |
| 3203 | `CHAIN_RECEIPT_NOT_FOUND` | Transaction receipt not found | Yes | EVM (Cosmos-EVM variant) |
| 3204 | `CHAIN_STATE_PRUNED` | State pruned/missing trie node | Yes | EVM |
| 3205 | `CHAIN_DATA_NOT_AVAILABLE` | Historical data not available | Yes | Universal |
| 3206 | `CHAIN_BLOCK_TOO_OLD` | Block results only for recent blocks | Yes | Cosmos |
| 3207 | `CHAIN_LOG_RESPONSE_TOO_LARGE` | Log query returned too many results | No | EVM |
| 3208 | `CHAIN_RESPONSE_TOO_LARGE` | Answer larger than the node serves in one reply, on every node alike (CometBFT genesis: use `genesis_chunked`) | No | Cosmos |

Chain-specific Tier-2 ranges also exist for **Solana** (3300-3319), **Starknet**
(3320-3339), **Bitcoin/UTXO** (3340-3359), and **NEAR** (3360-3379). See the
[registry source](https://github.com/Magma-Devs/smart-router/blob/main/protocol/common/error_codes.go)
for the full list. Most are non-retryable. The retryable exceptions are the Solana
`CHAIN_SOLANA_LEDGER_JUMP`, `CHAIN_SOLANA_BLOCK_STATUS_UNAVAILABLE`, and
`CHAIN_SOLANA_MIN_CONTEXT_SLOT_NOT_REACHED`; the Starknet `CHAIN_STARKNET_BLOCK_NOT_FOUND`,
`CHAIN_STARKNET_TX_HASH_NOT_FOUND`, and `CHAIN_STARKNET_UNEXPECTED_ERROR`; and the NEAR
block/chunk garbage-collection codes (`CHAIN_NEAR_UNKNOWN_BLOCK`, `CHAIN_NEAR_UNKNOWN_CHUNK`,
`CHAIN_NEAR_NOT_SYNCED_YET`).

---

## Layer D - User errors (`USER_*`, 4000-4999) {#layer-d-user-errors-user_-40004999}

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
