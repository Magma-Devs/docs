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
| A method the chain's spec does not list, or a request with no `method` | Sends it to a node anyway. If that node refuses it as unknown, the refusal is the answer and no other node is asked. |
| A `GET` with a WebSocket upgrade, on any path | Opens a WebSocket. Requests on it are served like a `POST`, and subscriptions work. See [Subscriptions](#subscriptions). |
| A `GET` without an upgrade | `405` with `Allow: POST`. On `/ws` and `/websocket` the answer is `426 Upgrade Required`. On the health path (default `/router/health`) it is the health answer. |
| `OPTIONS` | `204`, the CORS preflight answer. No node is called. |
| `DELETE`, `PUT`, `PATCH` | `405` with `Allow: POST`, on any path. No node is called. |

You set the interface per listener with `api-interface: "jsonrpc"` in the
[config file](../configuration/config-file.md). A chain whose spec has subscriptions,
such as Ethereum or Solana, needs a `ws://` or `wss://` node URL for them. A node without
one is still served over HTTP, without subscriptions.

## Requests the router answers itself

The router answers these without calling a node. In some of them the `id` is fixed
instead of copied from your request.

| Request | Status | Reply |
| --- | --- | --- |
| The body is not valid JSON | `200` | `-32700` `Parse error`, `id: -1` |
| JSON that is not a JSON-RPC request, for example a `method` that is not a string | `500` | `-32000` with the reason |
| The chain's spec has no API set for the request | `200` | `-32601` `Method not found`, `id: 1` |
| A method the spec disables, or one that only a disabled API collection lists, its own or an imported one | `500` | `-32000`, with a message that starts with `api is disabled` |
| [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) names a node this router does not have | `400` | `-32000`, `Selected provider is not configured` |
| A batch larger than `--max-batch-request-size` (default: no limit) | `429` | Code `429`, `Batch request size exceeded`, `id: 1` |
| An empty batch, or a batch element whose `params` is not an array or an object | `500` | `-32000` with the reason |
| XRP Ledger: `submit` or `submit_multisigned` inside a batch | `400` | `-32600` `Invalid Request`, asking you to send it as a single request |
| A batch that holds a write and a request that needs an add-on, such as `debug_traceTransaction`, unless every write in it needs that add-on too | `200` | `-32090` `REQUEST_REFUSED` for each request in it that has an `id`, asking you to send the write in its own request. See [Batches](#batches). |

The full shape of these replies is under [Replies the router writes](#replies-the-router-writes).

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
  `this transaction was not sent.`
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

| Case | Status | Body |
| --- | --- | --- |
| The body is not valid JSON | `200` | `{"jsonrpc":"2.0","id":-1,"error":{"code":-32700,"message":"Parse error","data":"Failed to parse the request body as JSON"}}` |
| The spec has no API set for the request | `200` | `{"jsonrpc":"2.0","id":1,"error":{"code":-32601,"message":"Method not found","data":""}}` |
| A batch over the size limit | `429` | `{"jsonrpc":"2.0","id":1,"error":{"code":429,"message":"Batch request size exceeded","data":""}}` |
| No node answered a read | `502`, or `504` for a timeout | `{"jsonrpc":"2.0","id":<your id>,"error":{"code":-32000,"message":"no answer from upstream: <kind of failure>","data":{"guid":"<guid>","router_error_code":<code>,"router_error_name":"<name>"}}}`. The kind of failure is a short phrase such as `connection refused`, `connection reset` or `DNS lookup failed`, and names no address. For a timeout the message is `no answer from upstream within <timeout>`. |
| No node accepted a write, and one may have received it | `200` | `{"jsonrpc":"2.0","id":<your id>,"error":{"code":-32096,"message":"Status unknown - this transaction may have been broadcast. Look up <hash> before signing anything new.","data":{"router_error":"OUTCOME_UNKNOWN","write_outcome":"unknown","tx_hash":"<hash>","guid":"<guid>"}}}`. Without a hash, `tx_hash` is left out and the message tells you to look the transaction up by the hash of your signed bytes. |
| No copy of a write left the router | `200` | The same shape, with code `-32093`, `-32092`, `-32091` or `-32090`, `router_error` `NO_PROVIDER_ANSWER`, `NO_PROVIDERS`, `PROVIDER_UNAVAILABLE` or `REQUEST_REFUSED`, `write_outcome` `not_sent`, and a message that ends with `this transaction was not sent.` |
| [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) names a node this router does not have | `400` | `{"jsonrpc":"2.0","id":<your id>,"error":{"code":-32000,"message":"Selected provider is not configured","data":{"guid":"<guid>","error":"Selected provider is not configured"}}}`. On a write it also carries `Router-Write-Outcome: not_sent`. |
| [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) names a node the router cannot use for the request: a backup, a blocked or busy node, or one that does not serve the request | `500` | `{"jsonrpc":"2.0","id":<your id>,"error":{"code":-32091,"message":"The selected provider cannot be asked.","data":{"guid":"<guid>","router_error":"PROVIDER_UNAVAILABLE"}}}`. On a write the reply is the `not_sent` one above. |
| Any other refusal or router failure | `500` | `{"jsonrpc":"2.0","id":<your id>,"error":{"code":-32000,"message":"<reason>","data":{"guid":"<guid>","error":"<reason>"}}}`. A URL or IP address in `<reason>` reads `[address]`. |
| Over the WebSocket: a message over the rate limit | - | Code `429`, `Too Many Requests`, with your `id` |
| Over the WebSocket: unsubscribing an id that is not yours | - | `-32603` `Internal error`, data `subscription not found`, with your `id` |
| Over the WebSocket: a subscribe or unsubscribe that failed | - | `{"Error_Received":"{\"Error_GUID\":\"<guid>\",\"Error\":\"<sentence>\"}"}`. This one is not shaped like JSON-RPC. The sentence is `could not start subscription` or `upstream unsubscribe failed`. When the router refused the request itself, for example over a limit, the reason is in the sentence too. |
| Over the WebSocket: any other failed request | - | The reply the same request gets over `POST`, without its status and headers: a node's JSON-RPC reply as it came, or the router's JSON-RPC error with your `id` and the `guid` in `error.data` |

`guid` matches the `Router-Guid` header. `router_error_code` and `router_error_name` are
the [error code](../reference/error-codes.md) of the failure. On a write, `router_error`
names the router's own error and `write_outcome` matches the `Router-Write-Outcome`
header. When the router writes one of these replies to a batch that holds a write, the
reply is an array with one error for each request in it that has an `id`: the write's error for a write, and
`NO_PROVIDER_ANSWER`, `NO_PROVIDERS`, `PROVIDER_UNAVAILABLE` or `REQUEST_REFUSED` for a read.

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

**A body that is not JSON.** The router answers without calling a node, with `id: -1`.

```bash
curl -s http://127.0.0.1:3360 -H 'Content-Type: application/json' -d '{"jsonrpc":'
```

```json
{"jsonrpc":"2.0","id":-1,"error":{"code":-32700,"message":"Parse error","data":"Failed to parse the request body as JSON"}}
```

**A subscription.** Open a WebSocket on any path and subscribe. Each notification
carries the subscription id the router gave you.

```json
> {"jsonrpc":"2.0","id":1,"method":"eth_subscribe","params":["newHeads"]}
< {"jsonrpc":"2.0","id":1,"result":"<your subscription id>"}
< {"jsonrpc":"2.0","method":"eth_subscription","params":{"subscription":"<your subscription id>","result":{...}}}
```
