---
title: "gRPC"
description: "How Smart Router serves gRPC: what the listener accepts and refuses, reflection and descriptors, which metadata passes, how it reads a node's status, how writes and streaming work, the health check, and the statuses the router sends itself."
---

# gRPC

A gRPC listener forwards each call to a node as the caller's bytes and returns the
node's reply unchanged. Cosmos Hub serves gRPC. This page covers what the listener
accepts, how the router learns a node's services, which metadata passes each way, how
it reads a node's status, how writes and streaming work, and the statuses the router
sends itself.

## How the router serves a gRPC call

| What comes in | What the router does |
| --- | --- |
| A unary call to any service and method | Forwards your request bytes unchanged to a node on the same method path. Bytes that are not a valid protobuf message are refused with `INVALID_ARGUMENT`, and no node is asked. |
| A call to a method the chain's spec does not list | Forwards it anyway. If that node refuses it, for example with `UNIMPLEMENTED`, the refusal is the answer and no other node is asked. |
| A method the chain's spec switches off (`"enabled": false`) | Refused with `UNIMPLEMENTED`, `The router does not serve this method`. No node is asked. See [Calls the router does not serve](#calls-the-router-does-not-serve). |
| A method the chain's spec marks as a write, for example `cosmos.tx.v1beta1.Service/BroadcastTx` | Sends it to several nodes at once. See [Writes](#writes). |
| A server-streaming call to a method the chain's spec declares as a subscription | Opens a stream. See [Streaming](#streaming). |
| Any other server-streaming call | Refused with `UNIMPLEMENTED`. See [Calls the router does not serve](#calls-the-router-does-not-serve). |
| A client-streaming or two-way-streaming call | Refused with `UNIMPLEMENTED`. See [Calls the router does not serve](#calls-the-router-does-not-serve). |
| Server reflection, for example `grpcurl list` | Answered by the router. See [Reflection and descriptors](#reflection-and-descriptors). |
| `grpc.health.v1.Health` | Answered by the router, with the same answer as the HTTP health check. It never reaches a node. See [Health check](#health-check). |
| gRPC-Web | Served on the same port, by the same rules and with the same statuses as gRPC. |
| A JSON request body (first byte `{` or `[`) | Converted to protobuf with the method's descriptor. The reply is protobuf. JSON that the method's message cannot read is refused with `INVALID_ARGUMENT`. When no node gives the router the method's descriptor, the request reaches no node (see [Replies the router writes](#replies-the-router-writes)). |
| `GET` on the health path (default `/router/health`) | `200 Healthy` or `503 Unhealthy` |
| `OPTIONS` | `204`, with the CORS headers |

You set the interface per listener with `api-interface: "grpc"` in the
[config file](../configuration/config-file.md).

- The listener speaks HTTP/2 without TLS. With `tls-enabled: true` it uses a
  self-signed certificate made at start. With grpcurl, use `-plaintext` without TLS, or
  `-insecure` with it.
- The router accepts a message of up to 512 MB from a client, and from a node unless the
  node URL's `grpc-config` sets `max-receive-message-size`.
- A node URL must start with `grpc://` or `grpcs://`.

## Reflection and descriptors

Forwarding a call needs no descriptor. The chain's spec decides how a method is treated:
its compute units, whether it is a write, how its block is read, whether it is a
subscription, and which headers pass.

The router needs a method's descriptor for a few things: answering reflection, reading
the block from a request or a reply, finding streaming methods, serving a stream, and
converting a JSON body. Descriptors come from the node's own server reflection, or from
a descriptor file, as set by `grpc-config` below. When a node gives none for a method, the
router uses the one another node of the chain gave, if that node's URL has the same
`descriptor-source` and descriptor file. At start, the router asks each node
for its services. It waits up to 15 seconds for this, then starts anyway.

**The router answers reflection itself.** It serves reflection v1 and v1alpha from a
snapshot of one node, so `grpcurl list` and `grpcurl describe` work against the router.

- The list shows that node's services, not the spec's.
- The node is the first one with a current snapshot, primary nodes before backups. A node
  held out of rotation because a spec check could not run is skipped while another node
  is in rotation.
- A snapshot is refreshed once it is 10 minutes old.
- Reflection is never forwarded to a node.
- With `descriptor-source: file`, reflection works even when the node serves none.

### `grpc-config`

Each gRPC node URL can carry a `grpc-config` block.

| Field | Default | What it does |
| --- | --- | --- |
| `descriptor-source` | `reflection` | `reflection`: descriptors come from the node's server reflection. `file`: only the descriptor file is used, so a node without reflection works. `hybrid`: the descriptor file first, then reflection for anything the file lacks. |
| `descriptor-set-path` | none | A binary `FileDescriptorSet`. It is read once, so a change needs a restart. Required for `file`. With `hybrid` and no file, only reflection is used. |
| `reflection-timeout` | `5s` | Time for one descriptor lookup. Must be between `100ms` and `30s`. |
| `allow-insecure` | `false` | Allows a `grpc://` URL. A `grpc://` URL needs it even with `auth-config.use-tls`. This is a different field from `auth-config.allow-insecure`, which skips certificate checks. |
| `max-receive-message-size` | 512 MB | The largest reply the router accepts from this node, in bytes. `0` keeps 512 MB. |

A node URL whose `grpc-config` cannot work is left out at start, with the reason in the
log: `file` without `descriptor-set-path`, an unknown `descriptor-source`, a
`reflection-timeout` outside `100ms` to `30s`, or a negative `max-receive-message-size`.
When none of a chain's primary gRPC URLs is valid, those are kept, with a warning, and
every request through them fails.

## Metadata

**From you to the node:**

- The router forwards only the headers the chain's spec declares for gRPC. For Cosmos
  Hub, that is `x-cosmos-block-height` and `grpc-metadata-x-cosmos-block-height`. For Sui,
  it is `x-sui-client-protocol-version`, which Sui's own clients send and which picks the
  shape of a `SimulateTransaction` reply. A forwarded header is part of the cache key.
- [Request headers](../api/directives.md) such as `router-stickiness` are read by the
  router and not forwarded.
- The router adds the node URL's `auth-headers` and, when tracing is on, the trace
  headers.
- The client's IP is not sent. `ip-forwarding` has no effect on gRPC.
- A header value gRPC cannot send (a byte outside printable ASCII, on a key that does
  not end in `-bin`) is refused with `INVALID_ARGUMENT` and
  `gRPC header "<name>" has a value gRPC cannot send` before any node is called.
- On a stream, none of your metadata goes to the node. The URL's auth headers still do.

**From the node to you:**

- The router passes only the node's `Content-Type`, `Content-Encoding`, `Retry-After`
  and `Date`, plus the headers the chain's spec declares for replies. The same rule
  applies to the node's trailers.
- On Sui, the spec declares the headers a Sui node puts on every reply, and they reach you
  with the node's values: `x-sui-checkpoint-height`, `x-sui-timestamp-ms`,
  `x-sui-timestamp`, `x-sui-epoch`, `x-sui-chain-id`, `x-sui-chain`,
  `x-sui-lowest-available-checkpoint` and `x-sui-lowest-available-checkpoint-objects`. The
  node's `server` header does not. A stream gets none of them while it runs. When the node
  ends a stream with a refusal whose status reaches you, the ones it sends come as
  trailers (see [Streaming](#streaming)).
- On success the node's headers come as response headers and its trailers as trailers.
  An error reply is trailers-only, so on an error both come as trailers.
- The router adds its own [response headers](../api/directives.md#response-headers). On
  success they come as response headers, and on an error as trailers.

**Block height.** On Cosmos Hub, `x-cosmos-block-height` sets the block a request asks
for: `latest`, `earliest` or a number. The router uses it to pick a node that holds that
block, and in the cache key. The header is forwarded to the node, and the node's own
`x-cosmos-block-height` comes back to you. The router never writes this header itself.

## How the router reads a gRPC reply

Any status other than `OK` is a node error. To tell whether an `OK` reply is an error, the
router reads the body of two methods only: Cosmos `BroadcastTx`, and on Sui
`ExecuteTransaction`, whose `OK` reply is a node error when it is not a valid protobuf
message.

A Cosmos `BroadcastTx` reply with status `OK`, a `tx_response.code` that is not `0` and
no block height is the node refusing the transaction. The router reads it as a node error,
as it does the same reply on [REST](rest.md#how-the-router-reads-a-rest-reply), and
classifies it by its code: for example `32` is `CHAIN_INVALID_SEQUENCE` (3012) and `13` is
`CHAIN_INSUFFICIENT_FEE` (3013). None is retried or counts against the node. A reply that
does not decode as a `BroadcastTxResponse` is a node error too. See [Writes](#writes).

On Cosmos chains, three message rules run next: `account sequence mismatch` is
`CHAIN_INVALID_SEQUENCE` (3012), `insufficient fee` is `CHAIN_INSUFFICIENT_FEE` (3013),
and `account not found` is `CHAIN_ACCOUNT_NOT_FOUND` (3107). None is retried or counts
against the node. So a `NOT_FOUND` that says `account not found` is not retried.

On Sui, two statuses in a reply to `sui.rpc.v2.TransactionExecutionService/ExecuteTransaction`
are read by Sui's own rules. `FAILED_PRECONDITION` is `CHAIN_DOUBLE_SPEND` (3015), which
does not count against the node. `RESOURCE_EXHAUSTED` is `NODE_RATE_LIMITED` (2005), even
without a retry delay. What reaches you for either is in [Writes](#writes).

On a Cosmos SDK chain, an `UNKNOWN` reply to `cosmos.tx.v1beta1.Service/BroadcastTx` that
says `codespace sdk code 2: tx parse error`, which celestia-app answers for bytes that do not
decode as a transaction, is the node refusing the transaction. It gets the code a
`BroadcastTx` refusal with code `2` in codespace `sdk` gets in
[Cosmos broadcast refusals](../reference/error-codes.md#cosmos-broadcast-refusals),
`CHAIN_TX_REJECTED` (3014), and it is not retried and does not count against the node. Any
other `UNKNOWN`, whatever its code, goes to the message rules above and the table below: for
example `codespace sdk code 26: invalid height: … is not ready; please wait for first block`,
which a node answers before it has a block, is `UNKNOWN_ERROR` (0). What reaches you is in
[Writes](#writes). Up to v1.8.1, the decode refusal was `UNKNOWN_ERROR` (0), and it lowered the
node's availability score.

The general rules follow, and the first match decides. *Counts against the node* means
the reply is evidence that the node is broken: the node is marked unhealthy and its
consecutive-failure count goes up (see [`--bench-after`](../reference/cli.md)).

| Node's status | Code | Retried on another node? | Counts against the node? |
| --- | --- | --- | --- |
| `INVALID_ARGUMENT` (3) | `USER_INVALID_PARAMS` (4003) | No | No |
| `NOT_FOUND` (5), `OUT_OF_RANGE` (11) | `NODE_DATA_NOT_HELD` (2017) | Yes | No |
| `UNIMPLEMENTED` (12) | `NODE_UNIMPLEMENTED` (2008) | Yes \* | No |
| `ABORTED` (10) | `NODE_ABORTED` (2019) | No | No |
| A message with `too many requests`, `rate limit`, `ratelimit` or `enhance_your_calm` | `NODE_RATE_LIMITED` (2005) | Yes, and the node is held off | No |
| `RESOURCE_EXHAUSTED` (8) with a retry delay (`grpc-retry-pushback-ms` or `retry-after`), whatever its message | `NODE_RATE_LIMITED` (2005) | Yes, and the node is held off for that delay | No |
| `UNAVAILABLE` (14), sent by the node | `NODE_SERVICE_UNAVAILABLE` (2006) | Yes | Yes |
| A message with `unimplemented`, `not implemented` or `service not found` | `NODE_UNIMPLEMENTED` (2008) | Yes | No |
| A reply that was not gRPC, for example a gateway's HTTP error page, with an HTTP status | The same code as the HTTP rows on [JSON-RPC](jsonrpc.md#how-the-router-reads-a-json-rpc-reply), for example `500` is `NODE_INTERNAL_ERROR` (2003) | As on JSON-RPC | As on JSON-RPC |
| `UNKNOWN` (2) or `INTERNAL` (13) saying the node's transaction index is switched off, for example `transaction indexing is disabled` | `NODE_METHOD_NOT_SUPPORTED` (2002) | Yes | No |
| `UNKNOWN` (2) or `INTERNAL` (13) saying the node holds no validator set for the height, `could not find validator set for height #<height>` | `CHAIN_DATA_NOT_AVAILABLE` (3205) | Yes | No |
| `INTERNAL` (13) saying the node could not decode the request, for example `grpc: failed to unmarshal the received message` | `USER_INVALID_REQUEST` (4002) | No | No |
| `INTERNAL` (13), `DATA_LOSS` (15) | `NODE_INTERNAL_ERROR` (2003) | Yes | Yes |
| `DEADLINE_EXCEEDED` (4), sent by the node before the router's deadline | `NODE_GATEWAY_TIMEOUT` (2014) | Yes | Yes |
| `CANCELED` (1), sent by the node before the router's deadline | `NODE_SERVER_ERROR` (2004) | Yes | Yes |
| Any other status, for example `PERMISSION_DENIED` (7), `UNAUTHENTICATED` (16), `RESOURCE_EXHAUSTED` (8) without a retry delay, or an `UNKNOWN` (2) that no rule above reads | `UNKNOWN_ERROR` (0) | Yes | No, but it lowers the node's availability score |

\* Retried on another node, except for a method the spec does not list: then the first
refusal is the answer.

For a reply that was not gRPC, the HTTP status is read only from the text gRPC writes for
it, `unexpected HTTP status code received from server: 500 (Internal Server Error)`. A
number elsewhere in a node's message is not read as a status. gRPC also gives such a reply
a status code, so a row above can decide first: a `404` arrives as `UNIMPLEMENTED`, and a
`502`, `503` or `504` as `UNAVAILABLE`. The HTTP statuses read are `401`, `404`, `405`,
`413`, `429`, `500` to `504`, `520` to `527`, and `530`.

**When the node never answered**, the router reads the failure itself. All of these are
retried and count against the node.

| Failure | Code |
| --- | --- |
| The router's own deadline passed, including a `DEADLINE_EXCEEDED` or `CANCELED` from the node that echoes it | `PROTOCOL_CONTEXT_DEADLINE` (1007) |
| Connection refused | `PROTOCOL_CONNECTION_REFUSED` (1002) |
| The node's name does not resolve | `PROTOCOL_DNS_FAILURE` (1003) |
| Network or host unreachable | `PROTOCOL_NETWORK_UNREACHABLE` (1009) |
| Any other failure to reach the node, for example a failed TLS handshake | `PROTOCOL_PROVIDER_UNAVAILABLE` (1012) |
| The connection broke during the call, before the node's status arrived: a reset, a closed connection, a stream reset by the node's side | `PROTOCOL_CONNECTION_RESET` (1005) or `PROTOCOL_CONNECTION_CLOSED` (1006) |

A connection that breaks during the call is not the node's answer, even though gRPC
reports it as `UNAVAILABLE`. It counts as no answer whether it breaks before any reply byte
or after the reply's headers. A write the node had may have run, so it is not sent again
(see [Writes](#writes)). The `UNAVAILABLE` row in the first table is only for a status the
node sent.

A call the router cancelled itself, for example because you went away or another node
answered first, does not count against the node. Neither does a call that ends at your own
deadline (`grpc-timeout`): the router stops waiting, and no node is blamed. A
`DEADLINE_EXCEEDED` or `CANCELED` the node sends before the router's deadline is the
node's own error, in the first table.

**When every node fails**, you get one node's own status, picked by kind: an error about
your request (one that is not retried) first, then a node that does not hold the data or
serve the method, then a node fault or an unknown status, then a rate limit, and last a
node that refuses the router itself, such as its credentials or plan. Among equals, the
first to arrive wins. **When no node answered**, you get the router's own status,
`UNAVAILABLE` or `DEADLINE_EXCEEDED` (see
[Replies the router writes](#replies-the-router-writes)), never the connection's error
text. A write that a node may have received, because its connection broke or it timed
out, gets `UNKNOWN` instead, with the message [Writes](#writes) gives for its method.

## Writes

A write is a method the chain's spec puts in the write category. On Cosmos Hub that is
`cosmos.tx.v1beta1.Service/BroadcastTx`. It is sent to several nodes at once, as on
every interface (see [Writes on every interface](index.md#writes-on-every-interface)).

- The first reply that accepts the write answers you. A `BroadcastTx` reply that refuses
  the transaction is a node error, not an acceptance. Code `19` in codespace `sdk` (the
  transaction is already in the mempool) counts as an acceptance: the router waits for a
  node that answers code `0`, and when none does, a code-19 reply answers you.
- If no node accepted the write and one of them may have received it, you get `UNKNOWN`.
  On Cosmos `BroadcastTx`, Sui's `ExecuteTransaction` and Concordium's
  `concordium.v2.Queries/SendBlockItem`, the message starts with
  `OUTCOME_UNKNOWN: Status unknown - this transaction may have been broadcast`, and names
  the hash to look up when the router can compute it. On any other write, the message
  contains `transaction status unclear`. A node whose connection broke while it had the
  write may have received it.
- A write the router refuses in
  [its own words](#refusals-the-router-answers-in-its-own-words), for example on a pin it
  cannot use, gets `UNAVAILABLE` only when the reply says no copy was sent
  (`router-write-outcome: not_sent`). Otherwise it gets `UNKNOWN` with the same sentence,
  since a copy may have reached a node.
- A node error that arrives after another node accepted the write does not count against
  that node.

On `BroadcastTx`, `ExecuteTransaction` and `SendBlockItem`, the router reads every node's
reply for whether the transaction may have run:

- A `BroadcastTx` refusal with code `5` in codespace `sdk` (insufficient funds) shows it
  did not run. Any other refusal code may not be final.
- On a Cosmos SDK chain, a `BroadcastTx` `UNKNOWN` saying
  `codespace sdk code 2: tx parse error` shows it did not run on the node that answered:
  that node could not decode the bytes as a transaction. Nodes running the chain's
  software decode alike, but a node on another version, during an upgrade for example,
  may decode them, and its reply then counts as above. When every node answers that, you
  get one node's `UNKNOWN` as it sent it, with `router-write-outcome: rejected`. Up to
  v1.8.1 you got the router's `UNKNOWN`, with `router-write-outcome: unknown`. An
  `UNKNOWN` with any other code may not be final.
- On `BroadcastTx` and `SendBlockItem`, a node's `PERMISSION_DENIED`, `UNAUTHENTICATED`,
  or `RESOURCE_EXHAUSTED` for a request larger than the node accepts, shows it did not
  run. On Sui, `PERMISSION_DENIED`, `UNAUTHENTICATED`, `UNIMPLEMENTED`, an
  `INVALID_ARGUMENT` from the request's own checks, and an `INTERNAL` saying the node
  could not decode the request show it did not run.
- Any other node status means it may have run, a rate limit included. On Sui that
  includes `FAILED_PRECONDITION` and every `RESOURCE_EXHAUSTED`.

When no node accepted the write and one reply means it may have run, you get the
`UNKNOWN` reply above, not a node's status. A node's `INVALID_ARGUMENT` to `BroadcastTx`
or `SendBlockItem` reaches you as the node sent it, unless another reply means the write
may have run.

The reply to these three writes carries
[`router-write-outcome`](../api/directives.md#response-headers): `accepted`, `rejected`,
`unknown` or `not_sent`. Beside it, `router-tx-hash` carries the transaction's hash when
the router can compute it. On an error both come as trailers. A node's `INVALID_ARGUMENT`
that reaches you as the node sent it carries neither.

On Sui the write is `sui.rpc.v2.TransactionExecutionService/ExecuteTransaction`. The router
reads each node's error by Sui's own meaning:

- `RESOURCE_EXHAUSTED` is a throttle, with or without a retry delay. The node is held off
  for the delay it names, or for the default hold-off, and the write is not sent again.
  The transaction may still run: the node keeps sending it after it answers. Look the
  transaction up before you sign a new one.
- `FAILED_PRECONDITION` means the transaction's objects are locked by another transaction.
  It does not count against the node.

`SimulateTransaction` is a read, and it is never cached, because nodes on different versions
answer it differently.

!!! note "A refused transaction arrives with status OK"
    A Cosmos node that refuses a transaction at its first check still replies `OK`, with
    a `tx_response.code` that is not `0`. The router reads that code and waits for the
    other nodes, so a node that accepts the transaction answers you. When every node
    refuses it with code `5`, you get one of the refusals unchanged, with status `OK`.
    With any other code, the refusal may not be final, and you get the `UNKNOWN` reply
    above. Read `tx_response.code` in the reply, and look the transaction hash up before
    you sign a new one.

## Streaming

The router serves a server-streaming call only for a method the chain's spec declares as
a subscription. Cosmos Hub declares none, so it has no streaming. Sui's spec declares
three: `sui.rpc.v2.SubscriptionService/SubscribeCheckpoints`, `SubscribeEvents` and
`SubscribeTransactions`.

- **Other server-streaming calls** are refused with `UNIMPLEMENTED`. See
  [Calls the router does not serve](#calls-the-router-does-not-serve).
- **Shared.** Clients that call the same method with the same request bytes share one
  stream on the node. When the router would place a new one on another node first, for
  example because this node left rotation, it opens one there, and later clients share
  that one once it is up: see
  [Subscriptions](../configuration/failover/backup.md#websocket-and-grpc-subscriptions).
  Up to v1.8.0, they all share the first one. Each client gets its own subscription id, in
  the response header `x-router-grpc-sub-id`. The node's stream closes when the last
  client leaves.
- **Messages.** The router decodes each message from the node with the method's
  descriptor and encodes it again before it sends it to its clients. A message carries no
  metadata.
- **Starting.** If the stream cannot start on a node, the router tries the next node, up
  to its retry limit (`--set-relay-retry-limit`), unless every node would refuse the
  request the same way. A node that takes the stream and then ends it before its first
  message, within 30 seconds, counts as a node the stream could not start on (see the
  table below). A stream that does not start ends with one of these statuses, and the
  request id is in the `router-guid` trailer:
    - `RESOURCE_EXHAUSTED`, `subscription limit reached`: the router's subscription limit
      is reached.
    - `INVALID_ARGUMENT`: the method's input message does not read your request
      (`the request message is not valid JSON for the method`, or
      `the request message does not decode as the method's input message`), or the router
      refuses the request as it refuses a wrong single-reply call, for example with
      `Selected provider is not configured`.
    - `UNIMPLEMENTED`, `the method is not a server-streaming method`: the node does not
      describe the method as server-streaming.
    - `UNAVAILABLE`, `subscription could not be started`: any other cause, for example no
      node or no descriptor was available. Subscribe again.

| What happens on the node's side | What your stream gets |
| --- | --- |
| The stream ends normally | It ends with `OK` |
| The node ends a new stream before its first message, within 30 seconds of opening it, with any status but `OK`, `INVALID_ARGUMENT`, `ABORTED` or `CANCELLED` | The router opens the stream on the next node, up to its retry limit, as when a stream cannot start, and you stay attached: your stream goes on from that node. A write is not sent to a second node. A node that is at fault (`UNAVAILABLE`, `INTERNAL`, `DEADLINE_EXCEEDED`) is counted against it, as a failed request is. A refusal of the router's key is not, nor is the node's answer about its own data or methods (`NOT_FOUND`, `OUT_OF_RANGE`, `UNIMPLEMENTED`, `FAILED_PRECONDITION`, `ALREADY_EXISTS`). When no attempt or node is left, your stream ends as the rows below say. A stream that stayed up longer ends or is restored as the rows below say. Routers up to v1.8.0 do not try another node. |
| The node refuses with `INVALID_ARGUMENT`, `NOT_FOUND`, `OUT_OF_RANGE`, `ALREADY_EXISTS`, `FAILED_PRECONDITION` or `UNIMPLEMENTED` | It ends with the node's status, message and details, with secrets removed as on a unary call, and with the node's headers and trailers that pass the rule in [Metadata](#metadata), all as trailers. Routers up to v1.8.0 send none of them. |
| The node refuses with `PERMISSION_DENIED`, `UNAUTHENTICATED` or `RESOURCE_EXHAUSTED` | It ends with `UNAVAILABLE`, `upstream refused the subscription`. A rate-limited node is also held off. |
| Any other error | The router opens the stream again on the same node, with a growing delay, and you stay attached. After more than 5 restores without progress it gives up: `UNAVAILABLE`, `upstream subscription lost`. A restore that stays up for 30 seconds counts as progress. |
| You fall 100 messages behind | It ends with `UNAVAILABLE`, `subscription ended: the client did not keep up with its pushes` |
| The node's URL leaves rotation and stays out for the head-stall grace (6 block times, at least 30 seconds) while another node could take the stream | It ends with `UNAVAILABLE`, `upstream left rotation, subscribe again`. Call again: the router places the new stream on a node in rotation. See [Subscriptions](../configuration/failover/backup.md#websocket-and-grpc-subscriptions). Up to v1.8.0, the stream stays on its node. |
| The router shuts down | It ends with `UNAVAILABLE`, `router is shutting down` |

## Calls the router does not serve

The router serves single-reply calls, and the server streams the chain's spec declares as
subscriptions. It refuses every other call with `UNIMPLEMENTED`, and no node is blamed. A
refusal ends that call only: the next call on the same connection is served. Do not retry
a refused call: use another method.

| Call | Message |
| --- | --- |
| A method the chain's spec switches off | `The router does not serve this method` |
| Any call on a chain whose spec serves nothing on gRPC: the spec is switched off, or its gRPC collection is switched off and does not list the method | The same |
| A client-streaming call (many requests, one reply) | `The router does not serve this gRPC call type: it serves single-reply calls, and the server streams the chain spec names as subscriptions` |
| A two-way-streaming call (many requests, many replies) | The same |
| A server-streaming call to a method the spec does not declare as a subscription | The same |

The router knows a call's shape from the method's descriptor (see
[Reflection and descriptors](#reflection-and-descriptors)). When it has none yet, it tells
the shape by what the call does, and refuses it the same way:

- When you send a second request message, the call is refused. Your first message may
  already have been sent to one or more nodes.
- When a node sends a second reply message, or ends its stream with no reply, the call is
  refused. One node was asked, and it is not blamed. No other node is asked.
- A two-way call that sends one message and then waits for a reply, without closing its
  side, cannot be told from a single-reply call. It is sent as one.

**Methods switched off on Sui and Concordium.** These stream their replies, and the router
does not serve them yet. Their specs switch them off, so a call to one is refused at once.
The testnet and devnet specs inherit the switch-off.

| Chain | Methods |
| --- | --- |
| Sui | `sui.rpc.v2.LedgerService/ListCheckpoints`, `ListTransactions`, `ListEvents` |
| Concordium | `concordium.v2.Queries/GetAccountList`, `GetAncestors`, `GetBakerList`, `GetBlockItems`, `DryRun` |

## Health check

The router answers the standard gRPC health service, `grpc.health.v1.Health`, itself. A load
balancer can use it the way it uses the HTTP health check.

- `Check` with the empty service name answers `SERVING` when the HTTP health check would
  answer `200 Healthy`, and `NOT_SERVING` when it would answer `503 Unhealthy`.
- `Check` with any other service name gets `NOT_FOUND`. `Watch` sends `SERVICE_UNKNOWN`
  once and stays open.
- `Watch` sends the status at once, then each change. The router checks for a change every
  second.
- `List` returns the empty service name with its status.

```bash
grpcurl -plaintext 127.0.0.1:3361 grpc.health.v1.Health/Check
```

```json
{"status": "SERVING"}
```

grpcurl finds the method through reflection, and the router's reflection describes
`grpc.health.v1.Health` from the node's descriptors. If the node cannot describe it, pass
the service's proto file with `-proto`.

## Replies the router writes

When the router speaks for itself, you get one of these statuses. The reply names the
router's own error in its `router-error` trailer, shown in the second column.

| Status | `router-error` | When |
| --- | --- | --- |
| `INVALID_ARGUMENT` (3), with one fixed sentence | `REQUEST_REFUSED` | The router refused the request itself, and no node received it: a `router-select-provider` name that none of the router's nodes carries (`Selected provider is not configured.`), a binary body that is not a protobuf message (`the request message is not a valid protobuf message`), or JSON the method's message cannot read (`the request message is not valid JSON for the method`) |
| `UNIMPLEMENTED` (12), `The router does not serve this method` | `REQUEST_REFUSED` | The chain's spec switches the method off, or serves nothing on gRPC. See [Calls the router does not serve](#calls-the-router-does-not-serve). |
| `UNIMPLEMENTED` (12), `The router does not serve this gRPC call type: ...` | `REQUEST_REFUSED` | A call the router does not serve. See [Calls the router does not serve](#calls-the-router-does-not-serve). |
| `UNIMPLEMENTED` (12), `The request was not sent: no provider asked describes this method` | `REQUEST_REFUSED` | A JSON request, and every node the router asked says it does not describe the method. No node received it. |
| `UNAVAILABLE` (14), `The request was not sent: no provider gave the router the definitions needed to build it` | `NO_PROVIDERS`, or `PROVIDER_UNAVAILABLE` when the request ended on a pinned node the router cannot use | A JSON request the router could not convert, because no node gave it the method's descriptor. No node received it. |
| `UNAVAILABLE` (14), `no provider answered the request` | `NO_PROVIDER_ANSWER` | No node answered: none could be reached, or each connection broke before the node's status came back. A write gets this only when no node can have received it (see [Writes](#writes)). |
| `DEADLINE_EXCEEDED` (4), message starting with `no provider answered within` | `NO_PROVIDER_ANSWER` | No node answered a read, and an attempt timed out. A write that timed out gets `UNKNOWN` instead, with the message [Writes](#writes) gives for its method. |
| `INVALID_ARGUMENT` (3), message `gRPC header "<name>" has a value gRPC cannot send` | `REQUEST_REFUSED` | A header the router forwards has a value gRPC cannot send (see [Metadata](#metadata)). No node is asked. Fix the header. |
| `INVALID_ARGUMENT` (3), message naming the cross-validation header, for example `invalid cross-validation max-participants: must be a positive integer` | `REQUEST_REFUSED` | A `router-cross-validation-max-participants` or `router-cross-validation-agreement-threshold` value the router cannot use. The messages are [listed below](#refusals-the-router-answers-in-its-own-words). No node is asked. Fix the header. |
| `UNAVAILABLE` (14), message the router's own sentence for the refusal, for example `Selected provider not available` | `PROVIDER_UNAVAILABLE`, `NO_PROVIDERS` or `NO_PROVIDER_ANSWER` | The router refused the request itself for one of the [reasons below](#refusals-the-router-answers-in-its-own-words), which also say which router error each gets. |
| `UNAVAILABLE` (14), message `cross-validation failed: insufficient successful responses` or `cross-validation failed: successful responses did not reach a diverse quorum` | `NO_PROVIDER_ANSWER` | A cross-validated call whose answers did not settle it. `router-cross-validation-failure-reason` gives the reason. |
| `UNKNOWN` (2), message starting with `OUTCOME_UNKNOWN: Status unknown - this transaction may have been broadcast` | `OUTCOME_UNKNOWN` | A write to Cosmos Hub's `BroadcastTx`, Sui's `ExecuteTransaction` or Concordium's `SendBlockItem` that a node may have received while none accepted it. The reply carries `router-write-outcome: unknown`. See [Writes](#writes). |
| `UNKNOWN` (2), message starting with `transaction status unclear` | `OUTCOME_UNKNOWN` | Any other write that a node may have received while none accepted it (see [Writes](#writes)). |
| `INTERNAL` (13), message `the router could not complete the request` | `ROUTER_FAULT` | Any other failure of a read, when no node was asked or the router failed itself. The reason is in the router's log, under the request id. |
| `UNAVAILABLE` (14), message `the router could not complete the request` | `NO_PROVIDER_ANSWER` | Any other failure of a read, once a node was asked and none gave an answer the router passes on. |
| `DEADLINE_EXCEEDED` (4), message `the router could not complete the request` | `NO_PROVIDER_ANSWER` | Any other failure of a read whose time ran out before an attempt came back. |
| `INTERNAL` (13), `the router failed to handle the request` | `ROUTER_FAULT` | The router failed while it handled the call. The details are in the router's log, under the request id. |
| `INTERNAL` (13), `unable to get method name` | `ROUTER_FAULT` | The method name could not be read |
| `UNAVAILABLE`, `INVALID_ARGUMENT`, `UNIMPLEMENTED` or `RESOURCE_EXHAUSTED` | `REQUEST_REFUSED`, `NO_PROVIDERS` or `NO_PROVIDER_ANSWER` when a stream could not start; none when the router gave up a stream | A stream could not start, or the router gave up a stream. See [Streaming](#streaming). |
| `CANCELED`, `DEADLINE_EXCEEDED` | None | You cancelled a stream, or its deadline passed |

Every reply in this table, except a stream the router gave up and the last row, carries
the request id in the `router-guid` trailer and the router error in the `router-error`
trailer. Its status also carries a `google.rpc.ErrorInfo` detail: `reason` is the router
error, `domain` is `smartrouter`, and `metadata` holds the request id as `guid`. On a
write, `metadata` also holds `write_outcome` and `tx_hash` when the reply carries
`router-write-outcome` and `router-tx-hash`. A node's reply never carries `router-error`,
so the trailer tells the router's reply from a node's with the same status. On the router's
replies, its own headers, for example the cross-validation ones, come as trailers.

A write that ends on a refusal in the router's own words, or on a failure the router could
not complete, gets `UNAVAILABLE` only when the reply says no copy of it was sent
(`router-write-outcome: not_sent`). Its `router-error` is then `PROVIDER_UNAVAILABLE`,
`NO_PROVIDERS` or `NO_PROVIDER_ANSWER`. Otherwise the write may have run, and it gets
`UNKNOWN` and `OUTCOME_UNKNOWN`, with the same message.

Up to v1.8.0, no reply carries `router-error` or the `ErrorInfo` detail, and
`unable to get method name` is `UNAVAILABLE`. A header value gRPC cannot send, a
cross-validation header the router cannot use, a refusal in the router's own words, a
cross-validated call that did not settle, another write whose outcome is unclear, and any
other failure get `UNKNOWN` with the message
`Failed to SendRelay ErrMsg: {"Error_GUID":"<guid>","Error":"<reason>"}`. `Error_GUID`
matches the `Router-Guid` header.

A node's error reaches you as the node sent it: the same status code, message and status
details, for example a `google.rpc.BadRequest` that names the field that is wrong, with
the node's trailers that pass the rule in [Metadata](#metadata). A stream the node ends
with such an error brings its headers and trailers the same way, as trailers (see
[Streaming](#streaming)); routers up to v1.8.0 send none of them on a stream. When every
node answers with an
error, you get one node's status, message and details, never a mix. A write is the
exception: when no node accepted it and one reply means it may have run, you get the
router's `UNKNOWN` reply, not a node's status (see [Writes](#writes)).

The router removes secrets, such as an API key, from the message and from the details.
On `PERMISSION_DENIED`, `UNAUTHENTICATED` and `RESOURCE_EXHAUSTED`, which are usually about
the router's own account at the node, it also masks the account the details name, such as a
project number, a consumer id or an account email. A detail the router cannot read
passes as the node sent it when it holds no secret, and is left out when it does.

### Refusals the router answers in its own words

These messages name the refusal and nothing else: no node's name and no address. A url or
IP address in one is written `[address]`.

| Message | When |
| --- | --- |
| `No pairings available.` | No node can take the request. |
| `No Providers For Addon` | The method needs an add-on that no node serves. |
| `Selected provider not available` | `router-select-provider` names a node the router cannot use for the request: a blocked node, or one that does not serve the request. Up to v1.8.5, also a backup. With `--shared-state`, a sticky session's binding can cause it too, on a router or cache sidecar up to v1.8.7 (later ones [move the session](../configuration/sticky-sessions.md#when-the-sessions-node-is-gone-or-down)). |
| `Selected provider name matches more than one provider` | The pinned name matches two nodes whose names differ only in letter case, and is spelled like neither. |
| `Selected provider cannot be retried` | The pinned node is busy, or the request's own `router-providers-block` names it. |
| `Sticky session provider cannot be retried` | The sticky session's node already failed this request, or the request's own `router-providers-block` names it. |
| `Sticky session provider cannot take this request; a sticky request is not served by another provider` | The sticky session's node is busy. |
| `pinned provider is too far behind the chain tip; a pinned request is not served by another provider` | The pinned node is too far behind the chain tip for the request. |
| `requested cross-validation maxParticipants exceeds available candidate endpoints` | Cross-validation asks for more participants than there are nodes for the request. |
| `cross-validation minGroups exceeds available distinct candidate provider groups` | Cross-validation asks for more groups than the nodes for the request span. |
| `per-group cross-validation requires maxParticipants >= minGroups * agreementThreshold` | A per-group policy whose participants cannot hold the agreement threshold in each group. |
| `per-group cross-validation: too few candidate groups have enough providers to each reach the agreement threshold` | Too few groups have enough nodes to reach the agreement threshold on their own. |
| `insufficient sessions for cross-validation consensus` | Fewer nodes could take the call than the agreement threshold. |
| `insufficient sessions for cross-validation consensus after consistency filter` | The same, once the nodes behind the chain tip are skipped. |
| `insufficient provider groups for cross-validation after consistency filter (insufficient-groups)` | Too few groups are left once the nodes behind the chain tip are skipped. |
| `all endpoints failed consistency pre-validation` | Every node picked for a cross-validated call is behind the chain tip. |

On a read, each of these is `UNAVAILABLE`. Its `router-error` is `PROVIDER_UNAVAILABLE` for
the six about a pinned or sticky node, and `NO_PROVIDERS` for the others.
`No pairings available.` and `No Providers For Addon` get `NO_PROVIDER_ANSWER` instead when
a node had already been asked. A write gets `UNAVAILABLE` only when no copy of it was sent
(see [Replies the router writes](#replies-the-router-writes)).

The cross-validation refusals also carry `router-cross-validation-status: failed` and
`router-cross-validation-failure-reason` (`insufficient-capacity` or `insufficient-groups`)
as trailers.

A cross-validation header the router cannot use gets `INVALID_ARGUMENT` with one of these
messages:

- `invalid cross-validation max-participants: must be a positive integer`
- `cross-validation max-participants header is required when using cross-validation`
- `invalid cross-validation agreement-threshold: must be a positive integer`
- `cross-validation agreement-threshold header is required when using cross-validation`
- `cross-validation agreement-threshold cannot be greater than max-participants`

## Example requests and replies

The router listens on `3361` in these examples. Replies are shortened with `...`. Unless
an example says otherwise, they follow the behaviour on this page and were not captured
from a running router.

**List the services.** The router answers from one node's reflection.

```bash
grpcurl -plaintext 127.0.0.1:3361 list
```

```text
cosmos.auth.v1beta1.Query
cosmos.bank.v1beta1.Query
cosmos.base.tendermint.v1beta1.Service
...
```

**A read.** The node's reply reaches you unchanged.

```bash
grpcurl -plaintext 127.0.0.1:3361 cosmos.base.tendermint.v1beta1.Service/GetLatestBlock
```

```json
{"blockId": {...}, "block": {...}}
```

**A read at a height.** `x-cosmos-block-height` sends the request to a node that holds
that block.

```bash
grpcurl -plaintext -H 'x-cosmos-block-height: 1000000' \
  -d '{"address":"cosmos1...","denom":"uatom"}' \
  127.0.0.1:3361 cosmos.bank.v1beta1.Query/Balance
```

```json
{"balance": {"denom": "uatom", "amount": "..."}}
```

**A node's error.** The node's status, message and details reach you as the node sent
them. A Sui node names the field that is wrong in a `google.rpc.BadRequest` detail. This
reply was captured from router v1.8.0 in front of `fullnode.mainnet.sui.io:443`, and is
the same as the node's own reply. Only the port is changed.

```bash
grpcurl -plaintext -d '{"object_id":"0xZZ"}' 127.0.0.1:3361 sui.rpc.v2.LedgerService/GetObject
```

```text
ERROR:
  Code: InvalidArgument
  Message: invalid object_id: Unable to parse Address (must be hex string of length 32)
  Details:
  1)  {
        "@type": "/google.rpc.BadRequest",
        "fieldViolations": [
          {
            "field": "requests[0].object_id",
            "description": "invalid object_id: Unable to parse Address (must be hex string of length 32)",
            "reason": "FIELD_INVALID"
          }
        ]
      }
```

**A method the router does not serve.** On Sui, `ListCheckpoints` is switched off, so the
router refuses it before any node is asked.

```bash
grpcurl -plaintext -d '{}' 127.0.0.1:3361 sui.rpc.v2.LedgerService/ListCheckpoints
```

```text
ERROR:
  Code: Unimplemented
  Message: The router does not serve this method
```

**No node answered a read.** Every node was unreachable, or its connection broke during the call.

```text
ERROR:
  Code: Unavailable
  Message: no provider answered the request
```

**A request the router refuses.** The request names a node that the router does not
have. The router refuses it with `INVALID_ARGUMENT` and one fixed sentence, and no node is
asked.

```bash
grpcurl -plaintext -H 'router-select-provider: no-such-node' \
  127.0.0.1:3361 cosmos.base.tendermint.v1beta1.Service/GetLatestBlock
```

```text
ERROR:
  Code: InvalidArgument
  Message: Selected provider is not configured.
```

**A pin on a node the router cannot use.** The refusal arrives as `UNAVAILABLE`, with the
router's sentence for it. The `router-error` trailer and the `ErrorInfo` detail name
`PROVIDER_UNAVAILABLE`, and the request id is in the `router-guid` trailer.

```text
ERROR:
  Code: Unavailable
  Message: Selected provider not available
```

**A cross-validation header the router cannot use.**

```text
ERROR:
  Code: InvalidArgument
  Message: invalid cross-validation max-participants: must be a positive integer
```
