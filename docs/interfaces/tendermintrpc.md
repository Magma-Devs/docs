---
title: "Tendermint RPC"
description: "How Smart Router serves Tendermint RPC (CometBFT): JSON-RPC over POST, URI-style GET and WebSocket, how it reads a node's reply, how broadcasts and subscriptions work, and the replies the router writes itself."
---

# Tendermint RPC

A Tendermint RPC listener serves a Cosmos chain's CometBFT RPC in three forms: JSON-RPC
over `POST`, URI-style `GET`, and WebSocket. The router reads a node's reply the same way
as on [JSON-RPC](jsonrpc.md), plus two rules of its own. The Cosmos Hub example config
serves it on port `3362`. This page covers what the listener accepts, how the router
reads a node's reply, how broadcasts and subscriptions work, and the replies the router
writes itself.

## How the router serves a Tendermint RPC request

| What comes in | What the router does |
| --- | --- |
| `POST` on any path, with a JSON-RPC body | Sends the body to a node byte for byte, so the node sees your own `id`. The path and query string are not passed on: the request goes to the node's URL from the config file. |
| A URI-style `GET`, for example `/status` or `/block?height=5` | Sends it to the node as that `GET`, with your path and query and no body. The path is the method. See [URI requests](#uri-requests). |
| A batch (a JSON array) | Sends the whole array to one node, as on [JSON-RPC](jsonrpc.md#batches). |
| `broadcast_tx_sync`, `broadcast_tx_async`, `broadcast_tx_commit`, `broadcast_evidence` | Sends it to several nodes at once. See [Writes](#writes). |
| A method the chain's spec does not list | Sends it to a node anyway. If that node refuses it as unknown, the refusal is the answer and no other node is asked. |
| A `GET` with a WebSocket upgrade, on any path | Opens a WebSocket. Requests on it are served like a `POST`, and subscriptions work. See [Subscriptions](#subscriptions). |
| `GET` or `HEAD` on `/ws` or `/websocket` without an upgrade | `426 Upgrade Required`, with `Upgrade: websocket` and the router's error |
| `GET` on the health path (default `/router/health`) | The health answer |
| `OPTIONS` | `204`. No node is called. |
| `DELETE`, `PUT`, `PATCH`, or any other method but `GET`, `HEAD`, `POST` and `OPTIONS` | `405 Method Not Allowed`, with `Allow: GET, HEAD, POST` and the router's error. No node is called. |

You set the interface per listener with `api-interface: "tendermintrpc"` in the
[config file](../configuration/config-file.md). Subscriptions need a `ws://` or `wss://`
node URL.

### URI requests

A URI-style `GET` such as `/block?height=5` goes to the node as that `GET`, with your
path and query and no body.

- Your path goes under the node URL's own path, and your query after the node URL's own
  query. A query parameter that the node URL or its `auth-query` sets is left out of
  yours, and so is one whose name starts with such a name followed by `[` or `.` (see
  [API key in a query parameter](../configuration/authentication.md#api-key-in-a-query-parameter)).
  The rest of your query goes as you sent it.
- The path starts at the first character after the leading slashes, however many you
  send: `//x/block` is the path `x/block`. A plain `.` or `..` segment is resolved, so
  `x/../block` and `//../block` are `block`, and the node gets the resolved path under the
  node URL's own path.
- A path with a backslash, or with a segment that is `.` or `..` only once it is cut at
  its first `;` or NUL, or only once it is decoded one more time (such as `%252e`, or
  `%252e%252e;%25`, where a `%` that starts no escape stays as it is), cannot be read.
  The router answers it with `400` and `The request path cannot be read.` without calling
  a node.
- The router reads the path as the method, to route and cache the request.
- The router does not check the values. The node judges them.
- The node's reply reaches you as the node sent it. CometBFT answers a URI request with
  `id: -1`.
- A `GET` of `/`, with or without a query, names no method, and a path with a broken
  `%` escape, such as `/block%zz`, cannot be read. The router answers both without calling
  a node (see [Requests the router answers itself](#requests-the-router-answers-itself)).

## Requests the router answers itself

The router answers these without calling a node, with its own JSON-RPC error object: code
`-32090` (`REQUEST_REFUSED`) and one sentence, except where the table names another code.
The replies are JSON-RPC's (see
[Requests the router answers itself](jsonrpc.md#requests-the-router-answers-itself) on the
JSON-RPC page); this table lists the ones a Tendermint RPC client meets most.

| Request | Status | Sentence |
| --- | --- | --- |
| The body is not valid JSON, or a `POST` with an empty body | `400` | Code `-32700`: `Parse error: the request body is not valid JSON.` |
| JSON that is not a request object or a batch of them, an empty batch, or a request with no `method` (or a batch in which no request has one) | `400` | `The request body is not a JSON-RPC request object or a batch of them.`, `The batch is empty.` or `Every request must name a method.` |
| A batch whose requests need different add-ons | `400` | `The batch holds requests that need different add-ons: send them in separate requests.` |
| A batch larger than `--max-batch-request-size` (default: no limit) | `400` | `The batch holds more requests than the <limit> the router accepts in one batch: split it.` |
| A `GET` of `/`, with or without a query | `400` | `Every request must name a method.` |
| A `GET` whose path cannot be read, such as `/block%zz` | `400` | `The request path cannot be read.` |
| A method the spec disables, or one that only a disabled API collection lists, its own or an imported one | `400` | `This API is disabled on this router.` |
| [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) names a node this router does not have | `400` | `Selected provider is not configured.` |
| A body over the router's size limit, or a header block over its read buffer | `400` | `The request body is larger than the <limit> bytes the router accepts.` or `The request headers are larger than the router accepts.` |
| A body in a `Content-Encoding` the router does not read, or one that does not decode | `415` or `400` | As on [JSON-RPC](jsonrpc.md#requests-the-router-answers-itself) |
| `GET` or `HEAD` on `/ws` or `/websocket` without an upgrade | `426`, `Upgrade: websocket` | `This path serves only WebSocket upgrades: an HTTP GET with Upgrade: websocket.` |
| Any method but `GET`, `HEAD`, `POST` and `OPTIONS` | `405`, `Allow: GET, HEAD, POST` | `This endpoint does not serve HTTP <method>.` |
| A batch that holds a write and a request that needs an add-on, unless every write in it needs that add-on too | `200` | `-32090` `REQUEST_REFUSED` for each request in it that has an `id`, asking you to send the write in its own request, and `Router-Write-Outcome: not_sent`. See [Writes](#writes). |

The `id` follows the request:

- **`POST` with one request:** your `id`. A request with no `id` gets `id: null`.
- **`POST` with a batch, or a body that is not JSON:** one error, under `id: null`. A
  batch that holds a write and a request that needs an add-on is the exception: one error
  for each request in it that has an `id`, under that `id`.
- **`GET`:** `id: -1`, as CometBFT answers a URI request.

`error.data.router_error` names the router error, and `error.data.guid` is the request id,
the value the `Router-Guid` header carries. When the router can read that a refused request
is a write, or a batch that holds one, the reply also carries `write_outcome: not_sent` and
`Router-Write-Outcome`, as on [JSON-RPC](jsonrpc.md#requests-the-router-answers-itself).

!!! note "Up to v1.8.0"
    Routers up to v1.8.0 answer most of these with `500`: on a `POST` with one request,
    `{"jsonrpc":"2.0","id":<your id>,"error":{"code":555,"message":"Rpc Error","data":"{\"Error_GUID\":\"<guid>\",\"Error\":\"<reason>\"}"}}`;
    on any other `POST`, the plain text `Internal Error`; on a `GET`,
    `{"error":"{\"Error_GUID\":\"<guid>\",\"Error\":\"<reason>\"}"}`. A `GET` of `/` and a
    `POST` with an empty body get `200` and `-32601`, a batch over the size limit `429`, and
    `/ws` without an upgrade a plain-text `426`.

## How the router reads a Tendermint RPC reply

The router reads a reply as on JSON-RPC:

- A reply with an `error` object is a node error. The router reads its `code` and
  `message`. It reads `data` only for `-32603`, where CometBFT puts the reason (see
  below).
- Any HTTP `5xx` is a node error, whatever the body. A `429` means the node is rate
  limited.
- A reply that is not a JSON-RPC envelope, for example HTML, or a body with neither
  `result` nor `error`, is a broken reply, and the router asks another node.

**Two rules are Tendermint's own.**

- A reply whose `result.response.code` is not `0`, with a `log` that is not empty, is a
  node error. In practice this is how `abci_query` reports an application error. A
  non-zero code with an empty `log` is an answer. The `log` is the application's own
  text, so it never makes the node at fault or rate limited.
- A `broadcast_tx_sync` whose `result.code` is not `0`, or a `broadcast_tx_commit` whose
  `result.check_tx.code` is not `0`, is a refused broadcast and a node error. See
  [Writes](#writes).

The router then matches the error the same way as on JSON-RPC: first the chain's rules,
then the general JSON-RPC rules.

- **Cosmos rules**, on a Cosmos SDK chain: `account sequence mismatch` is
  `CHAIN_INVALID_SEQUENCE` (3012), `insufficient fee` is `CHAIN_INSUFFICIENT_FEE` (3013),
  and `account not found` is `CHAIN_ACCOUNT_NOT_FOUND` (3107). None is retried or counts
  against the node.
- **Refused broadcasts**, on every chain, are read by their code in the Cosmos SDK
  codespace `sdk`: `32` is `CHAIN_INVALID_SEQUENCE` (3012), `19` is
  `CHAIN_TX_ALREADY_KNOWN` (3007), `13` is `CHAIN_INSUFFICIENT_FEE` (3013), and so on.
  Any other code, in any codespace, is `CHAIN_TX_REJECTED` (3014). None counts against
  the node.
- **CometBFT's internal errors**, on every chain: CometBFT answers most failures with
  `-32603` `Internal error` and the reason in `data`, inside a `200` or under a `5xx`.
  The router reads the reason. A pruned height (`height 5 is not available, lowest
  height is 1000`) is `CHAIN_STATE_PRUNED` and is asked of another node. A transaction
  already in the mempool (`tx already exists in cache`) is `CHAIN_TX_ALREADY_KNOWN`. Bytes
  that do not decode as a transaction, which celestia-app answers with the Cosmos SDK's
  reason ending in `tx parse error`, possibly followed by the SDK's source location in
  brackets, are `CHAIN_TX_REJECTED` (3014); up to v1.8.1 they were `NODE_INTERNAL_ERROR`.
  A full mempool, a transaction that is too large, a height
  above the chain's, an unknown transaction and a `broadcast_tx_commit` that timed out
  waiting for its block have rows too. A node whose configuration leaves out what you
  asked for (`transaction indexing is disabled`, `node is not persisting abci
  responses`), or that does not hold it for that height (`could not find results for
  height #5`), is asked of another node. `genesis
  response is large, please use the genesis_chunked API instead` is
  `CHAIN_RESPONSE_TOO_LARGE` (3208): every node answers it alike, so the first node's
  reply answers you. None of these counts against the node. A request that is wrong on every node,
  such as a height below 1 or a query that does not parse, is `USER_INVALID_PARAMS`, and
  the first node's reply answers you. A `-32603` whose reason has no row is
  `NODE_INTERNAL_ERROR`: retried, and counted against the node.
- **General rules:** the error code, then the message, then the HTTP status. They are in
  the table under [How the router reads a JSON-RPC reply](jsonrpc.md#how-the-router-reads-a-json-rpc-reply),
  with what each one means for retries and for the node.

On a read, a reply whose `error` object counts against the node is counted only once another
node answers the same request, as on [JSON-RPC](jsonrpc.md#how-the-router-reads-a-json-rpc-reply).
A read whose every error is such a reply can make one more attempt past the retry limit, its
[deciding attempt](../configuration/failover/backup.md#the-deciding-attempt). Up to v1.8.0
such a reply was counted at once, and the read stopped at the limit.

**When every node fails**, you get one node's own reply, picked by kind rather than by
arrival: an error about your request first, then a node that cannot serve it, then a
node fault, then a rate limit, then a node that refuses the router (`401`, `402`, `403`).
Among replies of one kind you get the first. A reply under an HTTP error status comes
back with its status and body unchanged. The router writes its own reply only when no
node answered.

## Writes

`broadcast_tx_sync`, `broadcast_tx_async`, `broadcast_tx_commit` and
`broadcast_evidence` are writes. They are sent to several nodes at once, as on every
interface (see [Writes on every interface](index.md#writes-on-every-interface)).
`check_tx` is a read.

- `broadcast_tx_sync` and `broadcast_tx_commit` wait longer than other requests: the
  router adds twice the chain's average block time to their timeout.
- The first reply that is not a node error answers you. A refused broadcast is a node
  error, so another node's acceptance answers you even when the refusal arrived first.
- A node error that arrives after another node accepted the write does not count against
  that node.
- When every node refused the broadcast, you get a refusal as the node sent it, with
  `router-identified-node-error: true`.
- When no node accepted the write and one of them may have run it, you get a `200` with
  the router's own error `-32096` `OUTCOME_UNKNOWN` and the header
  `Router-Write-Outcome: unknown` (see [Replies the router writes](#replies-the-router-writes)).
  A copy may have run when its node did not answer, or its connection broke after the
  write went out. When no node answered with its own JSON-RPC reply, a `5xx`, a `429` or a
  `200` that is not JSON-RPC counts too. Look the transaction up before you send it
  again.
- When no copy of the write left the router, you get a `200` with `-32093`
  `NO_PROVIDER_ANSWER` (or `-32092` `NO_PROVIDERS`, `-32091` `PROVIDER_UNAVAILABLE`) and
  `Router-Write-Outcome: not_sent`.
- A batch that holds a write and a request that needs an add-on is refused unless every
  write in it needs that add-on too, and nothing is sent. You get a `200` with
  `Router-Write-Outcome: not_sent` and `-32090` (`REQUEST_REFUSED`) for each request in it
  that has an `id`. Send each write in its own request. Routers up to v1.8.0 send such a
  batch when a write in it needs that add-on.
- When every node refused the router itself (`401`, `402`, `403`), you get a node's reply
  as it came, with `Router-Write-Outcome: rejected`.
- Tendermint RPC has no transaction hash formula in the router, so these replies carry no
  `Router-Tx-Hash`.

!!! warning "Read the code in a reply"
    The router reads a refusal only in `result.code` of `broadcast_tx_sync` and
    `result.check_tx.code` of `broadcast_tx_commit`, and only outside a batch. Inside a
    batch it does not know each element's method, so a refused broadcast there can answer
    you. A `broadcast_tx_commit` whose `result.tx_result.code` (`result.deliver_tx.code` on
    older nodes) is not `0` ran in a block and failed: that is an answer, the same from
    every node. `broadcast_tx_async` answers before the node checks the transaction, so
    its code is always `0`. Read the code in the reply, and look the transaction hash up
    before you sign a new one.

## Subscriptions

Subscriptions run over the WebSocket with `subscribe`, `unsubscribe` and
`unsubscribe_all`. A subscription is identified by its `query`.

- **Shared.** Clients that subscribe with the same query share one subscription on the
  node. When the router would place a new one on another node first, for example because
  this node left rotation, it opens one there, and later clients share that one once it is
  up: see
  [Subscriptions](../configuration/failover/backup.md#websocket-and-grpc-subscriptions).
  Up to v1.8.0, they all share the first one. The first client gets the node's reply to
  `subscribe`, with its own `id`. A client that joins later gets
  `{"jsonrpc":"2.0","id":<your id>,"result":<the node's first result>}`. Events arrive as
  the node sent them, with your subscribe `id`.
- **`unsubscribe`** takes the same `query` you subscribed with. A query that is not
  yours gets `-32603` `Internal error`, data `subscription not found`. If you are the
  last client on it, the router tells the node and returns the node's reply. Otherwise
  you get `{"jsonrpc":"2.0","id":<your id>,"result":true}`.
- **`unsubscribe_all`** ends every subscription on your connection and returns
  `{"jsonrpc":"2.0","id":<your id>,"result":{}}`. Closing the WebSocket does the same.
- **When the node's URL leaves rotation** and stays out for the head-stall grace (6 of the
  chain's block times, at least 30 seconds) while another node could take the
  subscription, the router closes your WebSocket with close code `1013` (`upstream left
  rotation, subscribe again`). That ends your other subscriptions on it too: reconnect and
  subscribe again, and the router places them on a node in rotation. See
  [Subscriptions](../configuration/failover/backup.md#websocket-and-grpc-subscriptions).
  Up to v1.8.0, a subscription stays on its node.
- **When the node's connection drops**, the router reconnects to the same node and
  subscribes again with the same query, and you stay attached. It waits between tries,
  from 100 ms up to 30 seconds, for up to 10 tries. After 5 restores that each lasted
  under 30 seconds, it gives up. When it gives up, or cannot reconnect or subscribe
  again, it closes your WebSocket with close code `1013` (try again later). That also
  ends your other subscriptions on it: reconnect and subscribe again. An error the node
  sends on the subscription ends only that subscription, with no restore and no message,
  and the WebSocket stays open.
- **Over HTTP**, `subscribe`, `unsubscribe` and `unsubscribe_all` are refused, and no node
  is called. That applies to a `POST`, alone or inside a batch, and to a `GET` such as
  `/subscribe?query=…`. The reply is `400`, the router's code `-32090`, and
  `REQUEST_REFUSED` in `error.data.router_error`, with the `guid` in `error.data` and in
  `Router-Guid`. A `POST` keeps your `id`, and a `GET`, which has none, gets `id: -1`. A
  batch is refused whole, with one error object under `id: null`, and nothing in it is
  sent. When it also holds a write, the object carries `error.data.write_outcome:
  "not_sent"`, and `Router-Write-Outcome` gives one value per request, `not_sent` for each
  write and `-` for anything else. Subscribe over the WebSocket instead. Up to v1.8.0,
  `subscribe` over HTTP went to one node like any read.
- **Limits** are the same as on [JSON-RPC](jsonrpc.md#subscriptions): 10 subscribes and
  20 unsubscribes per minute per connection, and a client that falls 100 events behind is
  dropped with close code `1013`.

## Replies the router writes

When the router answers a request itself, the body is a JSON-RPC error object with the
router's own code, on `POST` and `GET` alike. A `GET` gets `id: -1`. The codes, statuses and
sentences are JSON-RPC's: see
[Replies the router writes](jsonrpc.md#replies-the-router-writes) on the JSON-RPC page.

| Case | Status | Body |
| --- | --- | --- |
| A request refused before any node is called | `400`, `405`, `415` or `426` | See [Requests the router answers itself](#requests-the-router-answers-itself) |
| No node answered a read | `502`, or `504` for a timeout | `{"jsonrpc":"2.0","id":<your id>,"error":{"code":-32093,"message":"No provider answered this request.","data":{"router_error":"NO_PROVIDER_ANSWER","guid":"<guid>"}}}`. On a timeout the message is `No provider answered this request within <timeout>.` |
| No node can serve a read | `503` | `-32092` `NO_PROVIDERS`, `No provider can serve this request.` |
| The node [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) names cannot be asked (`The selected provider cannot be asked.`), or the request's [`router-providers-block`](../api/directives.md#steer-node-selection) excludes every node, on a read | `500` | `-32091` `PROVIDER_UNAVAILABLE` |
| The router failed in a way it did not expect | `500` | `-32094` `ROUTER_FAULT`, `The router could not complete this request.` |
| A write that no node accepted and that may have run | `200` | `{"jsonrpc":"2.0","id":<your id>,"error":{"code":-32096,"message":"Status unknown - this transaction may have been broadcast. Look up this transaction by the hash of your signed bytes before signing anything new.","data":{"guid":"<guid>","router_error":"OUTCOME_UNKNOWN","write_outcome":"unknown"}}}`, with `Router-Write-Outcome: unknown`. On a `GET` the `id` is `-1`. |
| A write of which no copy left the router | `200` | The same shape with `-32093` `NO_PROVIDER_ANSWER` (or `-32092`, `-32091`, or `-32090` `REQUEST_REFUSED` in a batch refused for an add-on), `write_outcome` `not_sent`, and `Router-Write-Outcome: not_sent`. A `router-providers-block` that excludes every node is `-32091`. |
| Over the WebSocket: a `subscribe` or `unsubscribe` that failed | - | `{"Error_Received":"{\"Error_GUID\":\"<guid>\",\"Error\":\"<sentence>\"}"}`. This one is not shaped like JSON-RPC. The sentence is `could not start subscription` or `upstream unsubscribe failed`. When the router refused the request itself, for example over a limit, the reason is in the sentence too. |
| Over the WebSocket: any other failed request | - | The reply the same request gets over `POST`, without its status and headers: a node's JSON-RPC reply as it came, or the router's JSON-RPC error with your `id` and the `guid` in `error.data` |

!!! note "Up to v1.8.0"
    Routers up to v1.8.0 answer a read no node answered with `-32000` and
    `no answer from upstream: <kind of failure>` (or `no answer from upstream within <timeout>`)
    on a `POST`, and with `{"error":"no answer from upstream: <kind of failure>"}` on a `GET`.

`guid` is the request id the `Router-Guid` header carries. A reply that is a node error
carries the header `router-identified-node-error: true`; the router's own replies do not.
Secrets in a node's error reply are removed.

## Example requests and replies

The router listens on `3362` in these examples. Bodies are shortened with `...`. They
follow the behaviour on this page and were not captured from a running router.

**A JSON-RPC read.** The node's reply reaches you unchanged, with your `id`.

```bash
curl -s http://127.0.0.1:3362 \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":3,"method":"status","params":{}}'
```

```json
{"jsonrpc":"2.0","id":3,"result":{"node_info":{...},"sync_info":{...},...}}
```

**A URI read.** The router sends it to the node as that `GET`. CometBFT answers with
`id: -1`.

```bash
curl -s 'http://127.0.0.1:3362/block?height=5'
```

```json
{"jsonrpc":"2.0","id":-1,"result":{"block_id":{...},"block":{...}}}
```

**A broadcast every node refused.** A refusal is a node error, so an acceptance from
another node would have answered you. Here every node refused, so you get a refusal as
the node sent it, with `router-identified-node-error: true`. Read `result.code`.

```bash
curl -s http://127.0.0.1:3362 \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":4,"method":"broadcast_tx_sync","params":{"tx":"..."}}'
```

```json
{"jsonrpc":"2.0","id":4,"result":{"code":5,"codespace":"sdk","log":"...","hash":"..."}}
```

**A subscription.** Open a WebSocket on any path and subscribe to a query.

```json
> {"jsonrpc":"2.0","id":1,"method":"subscribe","params":{"query":"tm.event='NewBlock'"}}
< {"jsonrpc":"2.0","id":1,"result":{}}
< {"jsonrpc":"2.0","id":1,"result":{"query":"tm.event='NewBlock'","data":{...},...}}
```
