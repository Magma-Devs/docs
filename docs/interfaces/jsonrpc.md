---
title: "JSON-RPC"
description: "How Smart Router serves JSON-RPC: what the listener accepts, how it reads a node's reply, which errors it retries, how batches, writes and subscriptions work, and the replies the router writes itself."
---

# JSON-RPC

A JSON-RPC listener sends each request to a node byte for byte and returns the node's
reply unchanged. Ethereum, Solana, Bitcoin and Hyperliquid are served this way. This
page covers what the listener accepts, how the router reads a node's reply, which errors
it retries, how batches, writes and subscriptions work, and the few replies the router
writes itself.

## How the router serves a JSON-RPC request

| What comes in | What the router does |
| --- | --- |
| `POST` on any path, with a JSON-RPC body | Sends the body to a node byte for byte, so the node sees your own `id`. The request goes to the node's URL from the config file, whatever path you used. The exception is a chain whose spec defines paths of its own (internal paths): a path the spec names goes to a node URL that serves that path. |
| A batch (a JSON array) | Sends the whole array to one node. See [Batches](#batches). |
| A method the chain's spec marks as a write | Sends it to several nodes at once. See [Writes](#writes). |
| A method the chain's spec does not list | Sends it to a node anyway, on the path you used. If that node refuses it as unknown, the refusal is the answer and no other node is asked. The exception is a chain whose spec serves several internal paths and no root, such as Avalanche: there, a method the spec does not list, sent on none of those paths, is refused (see [Requests the router answers itself](#requests-the-router-answers-itself)). |
| A request with no `method` | Refused with `400`. It is not sent to a node. |
| A `GET` with a WebSocket upgrade, on any path | Opens a WebSocket. Requests on it are served like a `POST`, and subscriptions work. See [Subscriptions](#subscriptions). |
| A `GET` without an upgrade | `405` with `Allow: POST` and the router's error, on `/ws` and `/websocket` too. On the health path (default `/router/health`) it is the health answer. |
| `OPTIONS` | `204`, the CORS preflight answer. No node is called. |
| `HEAD`, `DELETE`, `PUT`, `PATCH`, or any other method but `POST` and `OPTIONS` | `405` with `Allow: POST` and the router's error, on any path. No node is called. |

You set the interface per listener with `api-interface: "jsonrpc"` in the
[config file](../configuration/config-file.md). A chain whose spec has subscriptions,
such as Ethereum or Solana, needs a `ws://` or `wss://` node URL for them. A node without
one is still served over HTTP, without subscriptions.

## Requests the router answers itself

The router answers these without calling a node. Each reply is the router's own error
object (see [Replies the router writes](#replies-the-router-writes)): code `-32090`
(`REQUEST_REFUSED`) and one sentence, except where the table names another code. A single
request keeps your `id`. A batch, a body that is not JSON and a request with no `id` get
`id: null`, except a batch that holds a write and a request that needs an add-on: it gets
one error for each request in it that has an `id`, under that `id`.

| Request | Status | Sentence |
| --- | --- | --- |
| The body is not valid JSON | `400` | Code `-32700` (`router_error` still `REQUEST_REFUSED`): `Parse error: the request body is not valid JSON.` |
| JSON that is not a request object or a batch of them, such as a number, a string or an array of numbers | `400` | `The request body is not a JSON-RPC request object or a batch of them.` |
| An empty batch, `[]` | `400` | `The batch is empty.` |
| A request with no `method`, or a batch in which no request has one | `400` | `Every request must name a method.` In a batch where another request has a `method`, the one without goes to the node as you wrote it. |
| A batch larger than `--max-batch-request-size` (default: no limit) | `400` | `The batch holds more requests than the <limit> the router accepts in one batch: split it.` |
| A batch whose requests need different add-ons | `400` | `The batch holds requests that need different add-ons: send them in separate requests.` |
| XRP Ledger: `submit` or `submit_multisigned` inside a batch | `400` | `This chain does not accept that request inside a batch: send it as a single request.` |
| A method the spec disables, or one that only a disabled API collection lists, its own or an imported one | `400` | `This API is disabled on this router.` |
| A method the spec does not list, sent on none of the paths of a spec that serves several internal paths and no root, such as Avalanche | `400` | `This path is not served: send the request to one of <paths>.` A spec with one internal path and no root, such as Avalanche's P-chain, sends the request to that path instead. |
| A chain whose spec serves no API set, for example a disabled spec | `400` | `This router serves no JSON-RPC request for this chain.` |
| [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) names a node this router does not have | `400` | `Selected provider is not configured.` |
| Only one of the two cross-validation headers, or a value the router cannot use | `400` | `The cross-validation headers cannot be used: …`, or `The router-cross-validation-groups header cannot be used: …`, naming the rule |
| Cross-validation headers that ask for more nodes or groups than the router has for the request | `400` | `The cross-validation headers ask for more providers or provider groups than can serve this request: …`, naming what to lower |
| A body over the router's size limit, or a header block over its read buffer | `400` | `The request body is larger than the <limit> bytes the router accepts.` or `The request headers are larger than the router accepts.` |
| A body in more than one `Content-Encoding`, or in one other than `gzip`, `deflate` or `br` (`identity` counts as none, and `x-gzip` and `brotli` are read as `gzip` and `br`) | `415`, with `Accept-Encoding: gzip, deflate, br` | `The router reads a request body sent in one Content-Encoding: gzip, deflate or br.` |
| A body that does not decode as its `Content-Encoding` says | `400` | `The request body could not be decoded as its Content-Encoding says.` |
| A subscription method over HTTP, or a batch that holds one | `400` | See [Subscriptions](#subscriptions). |
| `GET` or `HEAD` without a WebSocket upgrade | `405`, `Allow: POST` | `This endpoint does not serve HTTP GET without a WebSocket upgrade: send JSON-RPC requests with HTTP POST.` On `/ws` and `/websocket`: `This path serves only WebSocket upgrades: an HTTP GET with Upgrade: websocket.` |
| Any other method but `POST` and `OPTIONS` | `405`, `Allow: POST` | `This endpoint does not serve HTTP <method>.` On `/favicon.ico`, any method but `GET`, `HEAD` and `OPTIONS` gets this with `Allow: GET, HEAD`. |
| A batch that holds a write and a request that needs an add-on, such as `debug_traceTransaction`, unless every write in it needs that add-on too | `200` | `-32090` `REQUEST_REFUSED` for each request in it that has an `id`, asking you to send the write in its own request. See [Batches](#batches). |

When the router can read that a refused request is a write, or a batch that holds one, the
reply also says it was not sent: `error.data.write_outcome` is `not_sent`, with
`error.data.tx_hash` when the router can compute the hash, and `Router-Write-Outcome` lists
one value for each request, in your order: `not_sent` for a write and `-` for a read (after
100 values, `see-log`). A refusal that holds no write carries neither.

!!! note "Up to v1.8.0"
    Routers up to v1.8.0 answer a body that is not JSON with `200`, `-32700` and `id: -1`, a
    request the spec has no API set for with `200`, `-32601` and `id: 1`, a batch over the size
    limit with `429` and code `429`, the XRP Ledger batch with `-32600`, and the other refusals
    with `-32000` and a status of `400` or `500`. They send a request with no `method` to a
    node, and answer `GET` on `/ws` and `/websocket` with `426` and the other `405`s with plain
    text.

## How the router reads a JSON-RPC reply

- A reply with an `error` object is a node error. `"error": null` is ignored.
- `"result": null` is an answer and reaches you. The exception is a single read that
  names a block by its number, such as `eth_getBlockByNumber` with `"0x10"`: the router
  asks one more node, and you get the null only when that node answers null too. That
  null is never cached. A tag such as `latest`, a batch, a write and a subscription get
  the null at once.
- A node error that says the record you asked for does not exist gets the same treatment on
  a single read. These errors are Solana's `-32009` (the slot was skipped, or is missing
  from long-term storage), and on Bitcoin-family chains bitcoind's `-5` `No such mempool or
  blockchain transaction`, `Transaction not in mempool`, `Block not found` and `Block hash
  not found`. The router asks one more node. If that node also says not found, you get the
  not-found reply as the node sent it, with `router-identified-node-error: true`, whether
  its status was `200` or a `5xx`. If that node has the record, you get its answer. When
  batch retries are on (`--disable-batch-request-retry=false`), a batch where every element
  is such an error is also asked of one more node. Other errors about data a node does not
  hold go to further nodes up to the retry limit, because another node may hold the data:
  Solana's `-32007`, NEAR's `UNKNOWN_BLOCK` and `UNKNOWN_CHUNK`, Starknet's `24` and `29`,
  bitcoind's other `-5` errors, and the `block not found` rows in the table below. Up to
  v1.8.0, Solana's `-32009` from the first node was your answer, unless its status was a
  `5xx`. That one, and with batch retries on a batch of bitcoind's not-founds, went on to
  further nodes up to the retry limit.
- A reply with neither `result` nor `error`, an empty body, or a body that is not a JSON
  object is a broken reply, and the router asks another node.
- The router reads the HTTP status too. A `5xx` is never an answer, even when its body
  holds a `result`. When its body is a JSON-RPC error, that error's code and message pick
  the row below. A `429` means the node is rate limited, whatever the body says.
- Chain-specific rules run first, for Solana, the Bitcoin family, Cosmos SDK chains,
  Starknet, NEAR, Stellar, Tron and XRP Ledger. EVM chains use only the general rules below. See
  [How classification works](../reference/error-codes.md#how-classification-works).

The general rules run in this order, and the first match decides: the error code, then
the message, then the HTTP status. So a code such as `-32603` decides before its message
is read, while `-32000` and codes the table does not name are read by their message.

*Counts against the node* means the reply is evidence that the node is broken: the node
is marked unhealthy and its consecutive-failure count goes up (see
[`--bench-after`](../reference/cli.md)).
On a read, a reply whose `error` object counts against the node is counted only once another
node answers the same request, and not at all when no node does. A read whose every error is
such a reply can make one more attempt past the retry limit, its
[deciding attempt](../configuration/failover/backup.md#the-deciding-attempt). A `502`, `504`,
`522` or `524`, or a `5xx` that no row names, is counted at once, whatever the body, and
leads to no deciding attempt. Up to v1.8.0 a reply whose `error` object counts against the
node was counted at once, and the read stopped at the limit.

| Reply | Code | Retried on another node? | Counts against the node? |
| --- | --- | --- | --- |
| **Error codes** | | | |
| `-32601` | `NODE_METHOD_NOT_FOUND` (2001) | Yes \* | No |
| `-32600` whose message says `unsupported method`, or `-32004` | `NODE_METHOD_NOT_SUPPORTED` (2002) | Yes \* | No |
| `-32700` | `USER_PARSE_ERROR` (4001) | No | No |
| `-32600` | `USER_INVALID_REQUEST` (4002) | No | No |
| `-32602` | `USER_INVALID_PARAMS` (4003) | No | No |
| `-32603` | `NODE_INTERNAL_ERROR` (2003) | Yes | Yes |
| `-32001` | `NODE_RESOURCE_NOT_FOUND` (2012) | Yes | No |
| `-32002` | `NODE_RESOURCE_UNAVAILABLE` (2013) | Yes | No |
| `-32003` | `CHAIN_TX_REJECTED` (3014) | No | No |
| `-32005` | `NODE_LIMIT_EXCEEDED` (2011) | No, and the node is held off | No |
| **Messages** (any other code, `-32000` included) | | | |
| `method not found`, `unknown method`, `method does not exist`, `invalid method` | `NODE_METHOD_NOT_FOUND` (2001) | Yes \* | No |
| `method not supported`, `pending state is not supported`, a method, RPC, endpoint or API that `is not available`, or `blocked` next to a method or RPC | `NODE_METHOD_NOT_SUPPORTED` (2002) | Yes \* | No |
| `rate limit`, `too many requests`, or code `429` | `NODE_RATE_LIMITED` (2005) | Yes, and the node is held off | No |
| `node is syncing`, `node is still syncing`, `catching up to the chain` | `NODE_SYNCING` (2007) | Yes | Yes |
| Data the node does not hold: `block not found` (3201), `transaction not found` (3202), `receipt not found` (3203), `missing trie node` or `historical state` (3204) | `CHAIN_*` | Yes | No |
| Bad input: a block number or hash such as `invalid block number` or `hex string without 0x prefix` (4004), an address such as `invalid address` (4005), hex such as `invalid hex` (4007) | `USER_*` | No | No |
| The chain refused the transaction: `nonce too low` (3001), `nonce too high` (3002), `insufficient funds` (3003), `intrinsic gas too low` (3004), `exceeds block gas limit` (3005), `transaction underpriced` or `fee too low` (3006), `already known` (3007, on chains that serve EVM JSON-RPC), `replacement transaction underpriced` (3008), `txpool is full` (3009), `oversized data` or `tx too large` (3010), `max fee per gas less than block base fee` (3011), `invalid signature` (3016) | `CHAIN_*` | No | No |
| Execution failed: `execution reverted` (3101, read before every other message), `out of gas` (3102), `stack limit reached` (3103), `invalid opcode` (3104), `write protection` (3105), `max code size exceeded` (3106), `out of counters` (3108) | `CHAIN_*` | No | No |
| `response is too big`, `exceeded max limit` | `CHAIN_LOG_RESPONSE_TOO_LARGE` (3207) | No | No |
| `unexpected end of JSON input` | `PROTOCOL_CONNECTION_RESET` (1005) | Yes | Yes |
| `all attempts exhausted`, or `-32000` with none of the messages above on a chain that serves EVM JSON-RPC | `NODE_SERVER_ERROR` (2004) | Yes | Yes |
| **HTTP status** | | | |
| `401` | `NODE_UNAUTHORIZED` (2016) | Yes \* | No |
| `404` | `NODE_ENDPOINT_NOT_FOUND` (2009) | Yes \* | No |
| `405` | `NODE_METHOD_NOT_ALLOWED` (2010) | Yes \* | No |
| `413` | `USER_REQUEST_TOO_LARGE` (4006) | No | No |
| `429` | `NODE_RATE_LIMITED` (2005) | Yes, and the node is held off for its `Retry-After` | No |
| `500` | `NODE_INTERNAL_ERROR` (2003) | Yes | Yes |
| `501` | `NODE_UNIMPLEMENTED` (2008) | Yes \* | No |
| `502` | `NODE_BAD_GATEWAY` (2015) | Yes | Yes |
| `503` | `NODE_SERVICE_UNAVAILABLE` (2006) | Yes | Yes |
| `504`, `522`, `524` | `NODE_GATEWAY_TIMEOUT` (2014) | Yes | Yes |
| `520`, `521`, `523`, `525`, `526`, `527`, `530` | `NODE_SERVER_ERROR` (2004) | Yes | Yes |
| **No match** | | | |
| An error in the reply body that no row names, for example a `400` or `403` | `UNKNOWN_ERROR` (0) | Yes | No, but it lowers the node's availability score |
| A `5xx` that no row names, or a `2xx` whose body is not JSON | `UNKNOWN_ERROR` (0) | Yes | Yes |

\* Retried on another node, except for a method the spec does not list: then the first
refusal is the answer.

The table shows the main wording of each message. The full list is in
[`error_classifier.go`](https://github.com/Magma-Devs/smart-router/blob/main/protocol/common/error_classifier.go).
The codes are explained in [Error codes](../reference/error-codes.md).

The HTTP statuses differ from REST. On JSON-RPC a `401` is `NODE_UNAUTHORIZED` and a
`404` is `NODE_ENDPOINT_NOT_FOUND`, and other `4xx` statuses have no row of their own.
A `5xx` also lowers the node's availability score, unless its body is a JSON-RPC error
that is not the node's fault, such as `-32602`. Under a `5xx`, an error code that is not
retried (for example `-32003`) is retried on another node all the same, unless it says
your request is wrong: `-32602`, or a revert with code `3`.

**When every node fails**, you get one node's own reply, with its status and body
unchanged. The router picks the reply that says the most about your request, not the
first to arrive: an error in the request itself (one that is not retried), then a node
that does not hold the data or serve the method, then a node fault, then a rate limit
(`429`), and last a node that refused the router (`401`, `402` or `403`). Any node's
reply is preferred over no answer at all. The router writes its own reply only when no
node answered, or for a write (see [Writes](#writes)).

## Batches

- The router sends the whole array to one node as one request and returns the node's
  array as the node sent it.
- A failed batch is not retried on another node, unless every attempt was rate limited.
  This is the default of `--disable-batch-request-retry`. See
  [Batch requests](../configuration/failover/retry.md#batch-requests).
- By default, a batch counts as a node error when any element failed, even if the others
  succeeded (`--batch-node-error-on-any`, `true` from v1.8.1). The router reads each element
  as it reads a reply sent alone, by its code and its message, and the worst failed element
  decides how the batch counts: a node that refused the router (`401`, `402` or `403`) is
  the worst, then a rate limit, then a node fault. A batch that holds a write counts as a
  node error only when no element succeeded.
- With `--batch-node-error-on-any false`, the default up to v1.8.0, a batch counts as a
  node error only when no element succeeded, so one successful element makes the whole
  reply an answer. The router then reads the messages of the failed elements, not their
  codes, so only the message rows of the table apply to a batch. Under either value, when
  every element is a rate limit, read by its own code and message, the batch is a rate
  limit.
- From v1.8.1, under either value, a batch with a failed element carries
  `router-identified-node-error: true`, and it is never cached or served from the cache,
  so a repeat of it reaches a node. On Tendermint RPC, an `abci_query` element whose
  `response.code` is not `0` is the application's answer: it keeps the batch out of the
  cache, but does not by itself add the header.
- A batch that contains a write is sent like a write, to several nodes at once, and is
  never sent again, even when every attempt was rate limited. Because one successful
  element makes the reply an answer, a node whose reads succeeded can answer you even if
  its write failed. Check the result of every element.
- A batch that holds a write and a request that needs an add-on, such as
  `debug_traceTransaction`, is refused unless every write in it needs that add-on too,
  and nothing is sent. You get a `200` with `Router-Write-Outcome: not_sent` and `-32090`
  (`REQUEST_REFUSED`) for each request in it that has an `id`. Send each write in its own
  request. Routers up to v1.8.0 send such a batch when a write in it needs that add-on.

## Writes

A write is a method the chain's spec puts in the write category: `eth_sendRawTransaction`
and `eth_sendTransaction` on Ethereum, `sendTransaction` on Solana, `sendrawtransaction`
and `submitpackage` on Bitcoin. It is sent to several nodes at once, as on every
interface (see [Writes on every interface](index.md#writes-on-every-interface)).

- The first node that accepts the write answers you. The router keeps delivering it to
  the other nodes for up to 5 seconds after that.
- An EVM transaction send (`eth_sendRawTransaction` or a variant, sent alone) is accepted
  when a node serves it or answers `already known` inside HTTP 200, whatever the other
  nodes answered. You get the serving node's answer, or else the first `already known`
  answer, with `Router-Write-Outcome: accepted` and, when the router has the hash,
  `Router-Tx-Hash`. See
  [A write a node holds is accepted](../configuration/failover/backup.md#a-write-a-node-holds-is-accepted).
- Each node gets the write once. It is never sent again, even when every node answered
  with a rate limit.
- A node error that arrives after another node accepted the write does not count against
  that node.
- If no node accepted the write and one of them may have received it (a timeout, a
  broken connection, a `429`, a `502`, `504`, `522`, `524` or a `5xx` the table does not
  name, whatever its body, or any other reply that is not the node's own JSON-RPC
  error), you get a `200` with the router's own error `-32096`
  (`OUTCOME_UNKNOWN`). The message starts with `Status unknown - this transaction may
  have been broadcast.` and names the transaction hash when the router can compute it.
  Look the transaction up before you sign a new one.
- If no copy of the write left the router, you get a `200` with `-32093`
  (`NO_PROVIDER_ANSWER`), `-32092` (`NO_PROVIDERS`), `-32091` (`PROVIDER_UNAVAILABLE`)
  or `-32090` (`REQUEST_REFUSED`, see [Batches](#batches)), and a message that ends with
  `this transaction was not sent.` A [`router-providers-block`](../api/directives.md#steer-node-selection)
  that excludes every node the write could go to is one of these: `-32091`.
- If the router refused the write for what the request says, before any node was asked,
  you get that refusal's `400` (see
  [Requests the router answers itself](#requests-the-router-answers-itself)), with
  `write_outcome: not_sent` and `Router-Write-Outcome: not_sent`.
- Otherwise, when no node accepted the write, you get a node's own reply as it came, for
  example `nonce too low` or `insufficient funds`.
- The router's own replies above carry `Router-Write-Outcome` (`unknown` or `not_sent`).
  When the nodes refused the router (`401`, `402` or `403`) and none may have received the
  write, you get a node's reply with `Router-Write-Outcome: rejected`. In each of these
  cases `Router-Tx-Hash` carries the transaction hash when the router can compute it.
- The reply carries `router-stateful-api: true` and
  [`router-fast-tx-participants`](../api/directives.md#response-headers). It never carries
  `Router-Retries`.
- On EVM chains, after `eth_sendRawTransaction`, the sender's `eth_getTransactionCount`
  with `pending` and lookups by the transaction hash prefer the node that accepted the
  write for `--read-your-writes-window` (default `30s`). See
  [Cache and read-your-writes](../configuration/failover/backup.md#cache-and-read-your-writes).

## Subscriptions

Subscriptions run over the WebSocket only, for the methods the chain's spec marks as
subscriptions: `eth_subscribe` on Ethereum, and on Solana `accountSubscribe`,
`blockSubscribe`, `logsSubscribe`, `programSubscribe`, `rootSubscribe`,
`signatureSubscribe`, `slotSubscribe`, `slotsUpdatesSubscribe` and `voteSubscribe`. The
matching unsubscribe method ends each one. Any other method sent over the WebSocket is
served like a `POST`.

- **Node URL.** A subscription needs a `ws://` or `wss://` node URL. Without one, a
  subscribe fails with `WebSocket subscriptions not available: no ws:// or wss://
  endpoints configured for chain <id>`.
- **Shared.** Clients that subscribe with the same method and the same params share one
  subscription on the node. When the router would place a new one on another node first,
  for example because this node left rotation, it opens one there, and later clients share
  that one once it is up: see
  [Subscriptions](../configuration/failover/backup.md#websocket-and-grpc-subscriptions).
  Up to v1.8.0, they all share the first one. Each client gets its own subscription id,
  and every notification it receives carries that id. Repeating the same subscribe on the
  same connection returns the id you already have.
- **Unsubscribe.** Send the chain's unsubscribe method with your id. You can remove only
  your own subscription. The node is told only when the last client leaves. Closing the
  WebSocket ends all your subscriptions.
- **When the node's URL leaves rotation** and stays out for the head-stall grace (6 of the
  chain's block times, at least 30 seconds) while another node could take the
  subscription, the router closes your WebSocket with code `1013` (`upstream left
  rotation, subscribe again`). That ends your other subscriptions on it too: reconnect and
  subscribe again, and the router places them on a node in rotation. A subscription that
  submits a transaction gets its last notification instead, saying its outcome is unknown,
  and a WebSocket that carries one stays open until it carries none. See
  [Subscriptions](../configuration/failover/backup.md#websocket-and-grpc-subscriptions).
  Up to v1.8.0, a subscription stays on its node.
- **When the node's connection drops**, the router reconnects and subscribes again with
  the same method and params. You keep your id. The router gives up when the reconnect or
  the new subscribe fails, or after more than 5 restores without progress; a restore that
  stays up for 30 seconds counts as progress. Then it closes your WebSocket with code
  `1013` (`upstream subscription lost`), so you can reconnect and subscribe again. An
  error the node sends on the subscription also ends it, with no restore, and the
  WebSocket stays open.
- **Over HTTP**, a subscribe or unsubscribe method is refused, and no node is called. That
  includes a batch that holds one. The reply is `400`, the router's code `-32090`, and
  `REQUEST_REFUSED` in `error.data.router_error`. The `guid` is in `error.data` and in
  `Router-Guid`. A single request keeps your `id` and gets `Subscriptions are served over
  WebSocket only: open a WebSocket connection to subscribe or unsubscribe.` A batch is
  refused whole: nothing in it is sent, and you get one error object, not an array, under
  `id: null`. When the batch also holds a write, the object carries
  `error.data.write_outcome: "not_sent"`, and `Router-Write-Outcome` lists one value per
  request in the batch's order: `not_sent` for each write and `-` for anything else. Up to
  v1.8.0 the request went to one node like a read, and that node's reply reached you.

| Limit | Default | When it is reached |
| --- | --- | --- |
| Subscribes per minute, per WebSocket connection | 10 | The subscribe is refused |
| Unsubscribes per minute, per WebSocket connection | 20 | The unsubscribe is refused |
| Notifications waiting for one client | 100 | The router drops the client and closes its WebSocket with code `1013` |
| WebSocket connections per client address | No limit (`--limit-parallel-websocket-connections-per-ip`) | The connection is closed with `Too Many Open Connections` |
| Messages per second, per connection | No limit (`--rate-limit-websocket-requests-per-connection`) | Each message over the limit gets error code `429` |
| Idle time | 20 minutes (`--limit-websocket-connection-idle-time`) | The connection is closed |

## Replies the router writes

When the router answers a request itself, rather than passing a node's answer on, the
body is a JSON-RPC error object with the router's own code:

```json
{"jsonrpc":"2.0","id":<your id>,"error":{"code":-32093,"message":"No provider answered this request.","data":{"router_error":"NO_PROVIDER_ANSWER","guid":"<guid>"}}}
```

- `error.code` is the router's code, from `-32090` to `-32096`. The one JSON-RPC code the
  router keeps is `-32700`, for a body that is not JSON. The router never answers with
  `-32000`, which is a node's code.
- `error.data.router_error` names the router error, and `error.data.guid` is the request
  id. Every reply the router writes carries the same id in the `Router-Guid` header.
- `error.message` is one sentence. It names no node, address or connection error. The
  router's log line carries the cause under the same request id.

| Code | `router_error` | Status | When |
| --- | --- | --- | --- |
| `-32090` | `REQUEST_REFUSED` | `400`, `405` or `415` | The router refused the request before calling a node. See [Requests the router answers itself](#requests-the-router-answers-itself). |
| `-32091` | `PROVIDER_UNAVAILABLE` | `500` | The node [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) names cannot be asked: it is blocked or busy, or does not serve the request (`The selected provider cannot be asked.`). Also when the request's [`router-providers-block`](../api/directives.md#steer-node-selection) excludes every node it could go to (`No provider this request could be sent to can be asked.`). |
| `-32092` | `NO_PROVIDERS` | `503` | No node can serve the request: none is left in the pool, every node is switched off or too far behind, or no node declares the add-on it needs (`No provider can serve this request.`). Also when too few nodes can serve it to [cross-validate](../configuration/failover/cross-validation.md) it (`Not enough providers can serve this request to cross-validate it.`). |
| `-32093` | `NO_PROVIDER_ANSWER` | `502` | Every node asked refused or dropped the connection, or no node gave an answer the router could pass back (`No provider answered this request.`). Also when the nodes ran out after one was asked. |
| `-32093` | `NO_PROVIDER_ANSWER` | `504` | No node answered in time (`No provider answered this request within <timeout>.`). |
| `-32093` | `NO_PROVIDER_ANSWER` | `429` | Every node asked was rate limiting, and none sent an answer to pass on (`Every provider asked is rate-limiting requests: try again later.`). |
| `-32093` | `NO_PROVIDER_ANSWER` | the request's status, `500` when it has none | Cross-validation: the nodes did not agree (`The providers did not agree on an answer.`), or too few answered (`Too few providers answered to cross-validate this request.`). |
| `-32094` | `ROUTER_FAULT` | `500` | The router failed in a way it did not expect (`The router could not complete this request.`). |
| `-32096` | `OUTCOME_UNKNOWN` | `200` | A write that no node accepted and that may have run. See below. |

`-32095` (`CLIENT_RATE_LIMITED`) is reserved and not sent.

A batch the router sent and no node answered gets an array with one error for each request
in it that has an `id`, under that `id`. A batch the router refused as a whole gets one
error, under `id: null`.

Writes get their own replies:

| Case | Status | Body |
| --- | --- | --- |
| No node accepted a write, and one may have received it | `200` | `{"jsonrpc":"2.0","id":<your id>,"error":{"code":-32096,"message":"Status unknown - this transaction may have been broadcast. Look up <hash> before signing anything new.","data":{"router_error":"OUTCOME_UNKNOWN","write_outcome":"unknown","tx_hash":"<hash>","guid":"<guid>"}}}`. Without a hash, `tx_hash` is left out and the message tells you to look the transaction up by the hash of your signed bytes. |
| No copy of a write left the router | `200` | The same shape, with code `-32093`, `-32092`, `-32091` or `-32090`, `router_error` `NO_PROVIDER_ANSWER`, `NO_PROVIDERS`, `PROVIDER_UNAVAILABLE` or `REQUEST_REFUSED`, `write_outcome` `not_sent`, and a message that ends with `this transaction was not sent.` |
| The router refused a write before any node was asked | `400` | `REQUEST_REFUSED`, with `write_outcome` `not_sent` and, when the router can compute it, `tx_hash` in `error.data` |

On a write, `write_outcome` matches the `Router-Write-Outcome` header. When the router writes
one of these replies to a batch that holds a write, the reply is an array with one error for
each request in it that has an `id`: the write's error for a write, and
`NO_PROVIDER_ANSWER`, `NO_PROVIDERS`, `PROVIDER_UNAVAILABLE` or `REQUEST_REFUSED` for a read.

Over the WebSocket there is no status and there are no headers:

| Case | Reply |
| --- | --- |
| A message over the rate limit | Code `429`, `Too Many Requests`, with your `id` |
| Unsubscribing an id that is not yours | `-32603` `Internal error`, data `subscription not found`, with your `id` |
| A subscribe or unsubscribe that failed | `{"Error_Received":"{\"Error_GUID\":\"<guid>\",\"Error\":\"<sentence>\"}"}`. This one is not shaped like JSON-RPC. The sentence is `could not start subscription` or `upstream unsubscribe failed`. When the router refused the request itself, for example over a limit, the reason is in the sentence too. |
| Any other failed request | The reply the same request gets over `POST`, without its status and headers: a node's JSON-RPC reply as it came, or the router's JSON-RPC error with your `id` and the `guid` in `error.data` |

!!! note "Up to v1.8.0"
    Routers up to v1.8.0 answer a read no node answered with `-32000` and
    `no answer from upstream: <kind of failure>` (or `no answer from upstream within <timeout>`),
    with `router_error_code` and `router_error_name` in `error.data`, and the other refusals
    and router failures with `-32000`, `500` and the reason in `error.data.error`. A request no
    node could be selected for gets `500` and `No pairings available.`.

The router also changes a node's reply in three cases:

- On Bitcoin-family chains (BTC and every chain whose spec imports it, such as LTC, DOGE,
  BCH, DASH and ZCASH), a node's reply, an error reply included, is rewritten as
  JSON-RPC 1.0: no `jsonrpc` field, and `error` and `result` are always present.
- Secrets in a node's error reply are removed.
- A reply served from the cache carries your request's `id`.

## Example requests and replies

The router listens on `3360` in these examples. Bodies are shortened with `...`. They
follow the behaviour on this page and were not captured from a running router.

**A read.** The node's reply reaches you unchanged, with your `id`.

```bash
curl -s http://127.0.0.1:3360 \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":7,"method":"eth_blockNumber","params":[]}'
```

```json
{"jsonrpc":"2.0","id":7,"result":"0x..."}
```

**A write.** The router sends it to several nodes at once and returns the first node
that accepts it. The headers name the nodes.

```bash
curl -i http://127.0.0.1:3360 \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":8,"method":"eth_sendRawTransaction","params":["0x..."]}'
```

```http
HTTP/1.1 200 OK
router-stateful-api: true
router-fast-tx-participants: [node-a node-b]

{"jsonrpc":"2.0","id":8,"result":"0x<transaction hash>"}
```

**A body that is not JSON.** The router answers `400` without calling a node, with
`id: null`.

```bash
curl -s http://127.0.0.1:3360 -H 'Content-Type: application/json' -d '{"jsonrpc":'
```

```json
{"jsonrpc":"2.0","id":null,"error":{"code":-32700,"message":"Parse error: the request body is not valid JSON.","data":{"router_error":"REQUEST_REFUSED","guid":"<guid>"}}}
```

**A subscription.** Open a WebSocket on any path and subscribe. Each notification
carries the subscription id the router gave you.

```json
> {"jsonrpc":"2.0","id":1,"method":"eth_subscribe","params":["newHeads"]}
< {"jsonrpc":"2.0","id":1,"result":"<your subscription id>"}
< {"jsonrpc":"2.0","method":"eth_subscription","params":{"subscription":"<your subscription id>","result":{...}}}
```
