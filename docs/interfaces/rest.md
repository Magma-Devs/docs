---
title: "REST"
description: "How Smart Router serves REST: how it forwards a request, which node statuses it retries, which count against the node, and what the caller gets."
---

# REST

A REST listener sends each HTTP request to a node that serves the chain's REST API and
returns the node's status and body unchanged. This page lists how the router reads every
HTTP status: which ones it retries on another node, which count against the node, and
which go back to the caller.

## How the router serves a REST request

| What comes in | What the router does |
| --- | --- |
| A method the chain's spec declares for REST, on any path, for example `GET /cosmos/base/tendermint/v1beta1/blocks/latest`. Cosmos and Aptos declare `GET` and `POST`. | Sends the same method, path and query string to a node. A `POST`, `PUT` or `PATCH` sends its body too. Any other method sends no body. A path the spec does not list is sent too. A query parameter that the node URL or its `auth-query` sets is left out (see [API key in a query parameter](../configuration/authentication.md#api-key-in-a-query-parameter)). |
| A write: a request the chain's spec marks as a write, for example `POST /cosmos/tx/v1beta1/txs` | Sends it to several nodes at once (see [Writes on every interface](index.md#writes-on-every-interface)). The first node that accepts it answers the caller. |
| A method the path is not served with, for example `PUT` on Cosmos | Not sent. The router answers `405`, with `Allow` naming the methods the path is served with (see [Replies the router writes](#replies-the-router-writes)). |
| `OPTIONS`, or a `GET` on the health check path (`/router/health` by default) | Not sent. The router answers itself: `204` with no body to `OPTIONS` (the CORS preflight), and the router's health to the health check path. |
| A WebSocket upgrade | Not served. A REST listener has no WebSocket route, so the request goes to a node as a plain `GET`. A REST chain has no subscriptions. |

You set the interface per listener with `api-interface: "rest"` in the
[config file](../configuration/config-file.md).

## How the router reads a REST reply

A REST node has no error object, so the router reads the HTTP status: **every status
outside 2xx is a node error**. The body still reaches the caller unchanged, except that
the router removes secrets, such as an API key, from a node's error reply. The reply
carries `router-identified-node-error` only when its body is a JSON object or array, never
on a 401, 402 or 403.

A 2xx reply is a node error in these cases:

- A write whose body is a Cosmos `tx_response` with a `code` that is not `0`. The router
  takes the error message from `tx_response.raw_log`, with the `code` and `codespace`
  when the node refused the transaction before it ran. On a read, a `tx_response` is the
  answer whatever its `code`.
- A write answered with an HTML page, such as a CDN or WAF page in front of the node.
- On java-tron's HTTP API (paths under `/wallet/`, `/walletsolidity/` and `/walletpbft/`):
  a body whose only member is `Error`, and a broadcast the node refused.
- On a chain whose spec declares `plain_text`, a read or a write whose body is not valid
  JSON, unless the list names its method (see [A 2xx that is not JSON](#a-2xx-that-is-not-json)).

The rules run from specific to general. A body that names what went wrong is matched
first, whatever the status, except that a read's 401, 402 or 403 is decided by its status
alone. The status alone is the fallback. A row that names a node software, such as the
Cosmos gateway or the Substrate sidecar, is read only on the chains of the family that runs
it and on a chain with no family (see
[Rows in a node software's words](#rows-in-a-node-softwares-words)).
*Counts against the node* means the reply is evidence that the node is broken: the node is
marked unhealthy and its consecutive-failure count goes up (see
[`--bench-after`](../reference/cli.md#retry-timeout-failover)).
On a read, three faults are counted only once another node answers the same request, and not
at all when no node does: a reply that counts against the node and whose body is a JSON
object, a [redirect not followed](#redirects), and a [2xx that is not JSON](#a-2xx-that-is-not-json).
A read whose every error is one of these can make one more attempt past the retry limit, its
[deciding attempt](../configuration/failover/backup.md#the-deciding-attempt). A `502`, `504`,
`522` or `524`, or a status in the *Any other 5xx* row, is counted at once, whatever the
body, and leads to no deciding attempt. Up to v1.8.0 a reply that counts against the node was
counted at once, and the read stopped at the limit.

The table is how the reply to a read is read. A write is never sent again, so the
retry column does not apply to it; what a write's reply means for the transaction is in
[What the caller gets on REST](../configuration/failover/backup.md#on-rest). Where a
write's code differs from a read's, the row says so.

These are the rules of routers built after v1.8.0. Up to v1.8.0, a REST 409 is
`CHAIN_TX_ALREADY_KNOWN` and not retried, a 407, 426 or 451 is `NODE_ACCESS_DENIED`, a body
phrase can decide a 401, 402 or 403, a body that says `endpoint not found`, `route not found` or
`path not found` is `NODE_ENDPOINT_NOT_FOUND` (2009) and one that says `method not allowed` is
`NODE_METHOD_NOT_ALLOWED`, whatever the status, a 404 on a path the spec does not list is retried
while a 401, 402, 403, 407, 426 or 451 there ends the request, any other 4xx is
`UNKNOWN_ERROR`, every node error carries `router-identified-node-error`, and a request
follows any redirect, a write's included.

A row that quotes a node software is read on the chains of the families it names and on a
chain with no family. Aptos's `mempool_is_full` is read on `Aptos` chains only.

| Reply | Code | Retried on another node? | Counts against the node? |
| --- | --- | --- | --- |
| Message starts with the node's sentence that the block is beyond its head, in any case and under any status: `Specified block number is larger than the current largest block` (the Substrate sidecar; `Substrate` chains) or `requested block height is bigger then the chain length` (the Cosmos gateway; `CosmosSDK` and `EVM` chains). The sentence may follow the gRPC status a Cosmos gateway on Cosmos SDK v0.45, or one with its gRPC server off, writes first: `rpc error: code = <code> desc = `. The same sentence later in the message, such as in a quote of the request, is not read by this row | `CHAIN_BLOCK_NOT_FOUND` (3201) | Yes | No |
| 400 whose message is nodeos's `Unknown Block` sentence, in any case, with nothing after it (EOS's nodeos; `EVM` chains). A 400 whose message holds those words inside other text is read by its status | `CHAIN_BLOCK_NOT_FOUND` (3201) | Yes | No |
| 500 with `is not available, lowest height` (the Cosmos gateway, pruned height; `CosmosSDK` and `EVM` chains) | `CHAIN_STATE_PRUNED` (3204) | Yes | No |
| 500 with `unable to retrieve header and parent` (the Substrate sidecar, unknown block; `Substrate` chains) | `CHAIN_BLOCK_NOT_FOUND` (3201) | Yes | No |
| 500 with `transaction not found` (the MultiversX gateway; `MultiversX` chains) | `CHAIN_TX_NOT_FOUND` (3202) | Yes | No |
| 500 with `decoding bech32 failed` (the Cosmos gateway, malformed address; `CosmosSDK` and `EVM` chains) | `USER_INVALID_PARAMS` (4003) | No | No |
| 500 answering a transaction search by events with the node's reason the query could not be read: it is too long, does not parse or compile, or names a `tx.hash` that is not hex (CometBFT through the Cosmos gateway; `CosmosSDK` and `EVM` chains) | `USER_INVALID_PARAMS` (4003) | No | No |
| 500 with `transaction indexing is disabled`, `the TxIndexer.Get method is not supported` or `the TxIndexer.Search method is not supported` (CometBFT through the Cosmos gateway, the node's transaction index is off; `CosmosSDK` and `EVM` chains) | `NODE_METHOD_NOT_SUPPORTED` (2002) | Yes | No |
| 500 with `could not find validator set for height #<N>` (CometBFT through the Cosmos gateway, the node does not hold that height's validator set; `CosmosSDK` and `EVM` chains) | `CHAIN_DATA_NOT_AVAILABLE` (3205) | Yes | No |
| 500 whose `error` starts with `LITE_SERVER_<code>: cannot find block <block>: ` and then `ltdb: block not found`, `lt not in db`, `ts not in db` or `seqno not in db`, as in `LITE_SERVER_NOTREADY: cannot find block (-1,8000000000000000) seqno=999999999: ltdb: block not found`, also after `getTransactions`' `cannot compute block with specified transaction: ` (toncenter, a block the node does not hold; `TON` chains) | `CHAIN_BLOCK_NOT_FOUND` (3201) | Yes | No |
| 500 whose `error` is `LITE_SERVER_<code>: cannot locate transaction in block with specified logical time` (toncenter's `getTransactions`, for a logical time and an account that name no transaction; `TON` chains) | `CHAIN_TX_NOT_FOUND` (3202) | Yes | No |
| 500 whose `error` starts with `LITE_SERVER_<code>: cannot apply external message to current state : inbound external message rejected by `, or is `LITE_SERVER_<code>: cannot apply external message to current state : Failed to unpack account state` (toncenter, a message its destination does not accept: a stale seqno, an expired message, a bad signature, an account with no contract; `TON` chains) | `CHAIN_TX_REJECTED` (3014) | No | No |
| 500 whose `error` is `LITE_SERVER_<code>: cannot send external message : duplicate message` (toncenter, a message the node was sent a moment ago; `TON` chains) | `CHAIN_TX_ALREADY_KNOWN` (3007) | No | No |
| 500 whose `error` starts with `INVALID_BAG_OF_CELLS: `, or is `Failed to unpack Message` (toncenter, bytes that are no message; `TON` chains) | `USER_INVALID_PARAMS` (4003) | No | No |
| 507 with `error_code` `mempool_is_full` (Aptos, transaction submit; `Aptos` chains) | `CHAIN_MEMPOOL_FULL` (3009) | No | No |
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
| Any other 5xx (505 to 511, 528, 529, 531 to 599) | `NODE_UNLISTED_SERVER_ERROR` (2022) | Yes | Yes |
| 409 | `NODE_UNRECOGNIZED_ERROR` (2020); on a write, `CHAIN_TX_ALREADY_KNOWN` (3007) | Yes | No |
| 400, 406, 411, 412, 414, 415, 416, 417, 428, 431 | `USER_INVALID_REQUEST` (4002) | No | No |
| 422 | `USER_INVALID_PARAMS` (4003) | No | No |
| 413 | `USER_REQUEST_TOO_LARGE` (4006) | No | No |
| Any other 4xx (418, 421, ...), or a reply no rule above reads | `NODE_UNRECOGNIZED_ERROR` (2020); on a write, `UNKNOWN_ERROR` (0) | Yes | No |
| 3xx | A read follows a redirect within the node url's own site (see [Redirects](#redirects)). One it does not follow ends the attempt with no answer: `NODE_URL_REFUSED` (2021) | Yes | On a read, yes, once another node answered the same request. On a write, or a broadcast the spec does not list, yes, at once |
| A read's 2xx whose body is not valid JSON, on a chain that declares `plain_text` (see [A 2xx that is not JSON](#a-2xx-that-is-not-json)) | `NODE_BAD_GATEWAY` (2015) | Yes | Yes, once another node answered the same request |

The codes are explained in [Error codes](../reference/error-codes.md).

Every 5xx also lowers the node's availability score, which the router ranks nodes by,
even on a row where it does not count against the node. Two replies are the exception: a
500 with a JSON body that the router reads as not the node's fault, such as the 500 rows
above on the chains that read them, and Aptos's `mempool_is_full`.

The toncenter rows are read from v1.8.7. They read the start of the `error` text in
toncenter's body, `{"ok":false,"error":"<text>","code":500}` (`{"error":"<text>"}` on
`/v3`), letter case included. A write does not take one of them as the node's answer, because a wallet refuses
a message that already ran with the same text as one that never did. So when no node
accepts a write, the caller gets the router's `500` with `OUTCOME_UNKNOWN` (see
[What the caller gets on REST](../configuration/failover/backup.md#on-rest)). Up to v1.8.6,
each of these 500s is `NODE_INTERNAL_ERROR` and counts against the node.

### Rows in a node software's words

The Substrate API sidecar, the Cosmos SDK's gRPC gateway, nodeos, the MultiversX gateway
and, from v1.8.7, toncenter (TON's HTTP API) each word their errors their own way. The rows
that quote them are read by the chain's family, which a chain takes from its spec (see
[Chain families](../reference/error-codes.md#chain-families)):

| Family | Rows it reads |
| --- | --- |
| `Substrate` | The sidecar's: its beyond-head sentence, and a 500 with `unable to retrieve header and parent` |
| `CosmosSDK` | The gateway's: its beyond-head sentence, a 500 with `is not available, lowest height` or `decoding bech32 failed`, and the 500s in which it hands on CometBFT's answer (a transaction search's query, a transaction index that is off, a validator set the node does not hold) |
| `EVM` | nodeos's 400 `Unknown Block` (EOS and EOST serve nodeos on REST), and every row of the gateway's (CANTO's REST interface is the Cosmos gateway) |
| `MultiversX` | A 500 with `transaction not found` |
| `TON` | From v1.8.7, toncenter's 500s: a block the node does not hold (`CHAIN_BLOCK_NOT_FOUND`), a transaction it cannot locate (`CHAIN_TX_NOT_FOUND`), a message its destination refuses (`CHAIN_TX_REJECTED`) or the node already has (`CHAIN_TX_ALREADY_KNOWN`), and bytes that are no message (`USER_INVALID_PARAMS`). A write does not take them as the node's answer |
| A chain with no family | Every row of the five families above. Its node software is not known, so no row is ruled out |

- These rows read REST replies only, GraphQL's included. A JSON-RPC, Tendermint RPC or gRPC
  reply never reaches them.
- On a chain of any family, the five above included, a body in the words of a node
  software its family does not run is read past these rows: by the family's own rows, then
  by the rows every chain reads (the status). Only a chain with no
  family reads every node software's rows. On a Substrate chain, for example, a 400 with
  the gateway's beyond-head sentence or nodeos's `Unknown Block` is `USER_INVALID_REQUEST`
  and not retried, a 404 with the gateway's beyond-head sentence is `NODE_DATA_NOT_HELD`,
  and a 500 with `is not available, lowest height`, `decoding bech32 failed` or
  `transaction not found` is `NODE_INTERNAL_ERROR`: retried, and counted against the node.
- The order is: the family's own rows (such as Aptos's `mempool_is_full`), then a refused
  Cosmos or Tron broadcast, read by its code (see
  [Cosmos broadcast refusals](../reference/error-codes.md#cosmos-broadcast-refusals)), then
  these rows, then the rows every chain reads: the statuses. A refused
  broadcast whose log quotes one of these phrases keeps the refusal's code. On a `CosmosSDK`
  chain the family's own rows open with the refused broadcast's code, so a refusal is read by
  its code before Cosmos's `account sequence mismatch` or `insufficient fee` row reads its
  log.

Up to v1.7.2, every chain read the sidecar's, the gateway's, nodeos's and MultiversX's rows,
whatever its family.

### Redirects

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
`OUTCOME_UNKNOWN`, not a `502`, and the redirect counts against the node at once. What the
write's reply means is in
[What the caller gets on REST](../configuration/failover/backup.md#on-rest).

### A 2xx that is not JSON

Any 2xx body is the node's answer, unless the chain's spec opts in by declaring
`plain_text` in its `errors` section. Only the specs bundled in the router's image opt a
chain in: a spec the router loads from another source does not. On such a chain, a read's
2xx whose body is not valid JSON (an HTML page, plain text, an empty body) is not the
node's answer: `NODE_BAD_GATEWAY`, and another node is asked. The methods the list names
keep any body as their answer. A 204, a 205 and a reply to a `HEAD` are never read this
way, because they have no body by design. A chain whose spec declares nothing keeps every
2xx body as its answer.

On a chain that declares `plain_text`, a write's 2xx whose body is not valid JSON is not the
node's answer either, unless the list names the write. It does not count against the node, because the write may
have run: when no node accepts the write, the caller gets the router's `500` with
`OUTCOME_UNKNOWN` (see [What the caller gets on REST](../configuration/failover/backup.md#on-rest)).
A broadcast the spec does not list keeps any 2xx body as its answer.

On a read, a redirect not followed and a 2xx that is not JSON count against the node's
consecutive-failure count only once another node answered the same request, and a read whose
every error is one of them can make its
[deciding attempt](../configuration/failover/backup.md#the-deciding-attempt). On a write, or
a broadcast the spec does not list, a redirect not followed counts at once.

## Statuses the router retries on another node

### A 404 is retried

A plain 404 means "not here": the node does not hold the data, has not seen it yet, or a
gateway in front of it does not route the path. Another node may answer, so the router
tries one. The node that answered 404 is not scored. The reply then carries a
`Router-Retries` header that counts the extra attempt (see
[Response headers](../api/directives.md#response-headers)).

A 404 whose body names a missing endpoint, route or path is a route refusal,
`NODE_ENDPOINT_NOT_FOUND`. It is also retried on another node, and the node that refused
is not scored.

### A 401, 402 or 403 is retried

These are the endpoint refusing the router itself: its credentials, its plan or quota, a
WAF or IP rule. On a read the status decides, whatever the body says, because a refusal
page can carry any text, a route phrase included. Each provider has its own credentials
and rules, so another provider can serve the same request. The router tries one and does
not blame the refusing node. A 407, 426 or 451 (a proxy that wants credentials, a protocol
the node will not speak, a region it will not serve) is retried the same way on a read, as
`NODE_UNRECOGNIZED_ERROR`: it says this node cannot serve the request, not that it refuses
the router's key.

### A bare 409, any other 4xx, and a reply no rule reads are retried without blame

On a read, they are `NODE_UNRECOGNIZED_ERROR`. The router cannot tell whether the request
or this node is at fault, so it asks another node and does not count the reply against
this one.

### A 429 is retried, and the node is held off

A 429 is `NODE_RATE_LIMITED`. The router tries another node and holds the rate-limited
node off. The node is busy, not broken, so it is not marked unhealthy.

### On a path the spec does not list, a 404, 405 or 501 ends a read

The router sends a path the chain's spec does not list to a node too. A 404, 405 or 501
there ends a read at the first node: every node is expected to give that answer for a path
the chain does not define, so asking another one costs a call and changes nothing. Any
other reply to such a read asks another node, a 401, 402 or 403 included. A broadcast the
spec does not list goes to one node at a time, not to several at once. A 404 or a 5xx
there asks another node, and a 401, 402, 403, 405, 407, 426, 451 or 501 ends it at the
first node.

## When a 500 counts against the node

A 500 with a JSON body that the router reads as not the node's fault, such as the 500 rows
in the table above or a Cosmos `account sequence mismatch`, is the node's answer. It does
not count against the node and does not lower its availability score. Any other 500 is
`NODE_INTERNAL_ERROR` and counts against the node. A broken node that answers 500 with an
empty or HTML body is still taken out of rotation.

Up to v1.8.0, a 400 with `unknown block` anywhere in its message is `CHAIN_BLOCK_NOT_FOUND`,
and a transaction search's 500 that names a query the node could not read is
`NODE_INTERNAL_ERROR`: asked of another node and counted against this one.

## Writes are not retried

The retries on this page are for reads. A write goes to several nodes at once and is never
sent again, not even when every node it went to was rate limited: a gateway can answer
429 after it passed the write on. The first node that accepts the write answers the
caller, whatever the other nodes replied. `Router-Retries` is always `0` for a write, so
the header is absent.

What the caller gets when no node accepts the write, and when the reply carries
`Router-Write-Outcome`, is in
[What the caller gets on REST](../configuration/failover/backup.md#on-rest).

## Replies the router writes

When the router answers a REST request itself, the body is one JSON object:

```json
{"error":{"code":"NO_PROVIDER_ANSWER","message":"No provider answered this request.","data":{"router_error":"NO_PROVIDER_ANSWER","guid":"7715794963569727594"}}}
```

- `error.code` and `error.data.router_error` name the router error. The names are the ones JSON-RPC uses.
- `error.data.guid` is the request id, the same value as the `Router-Guid` header. Every reply the router writes carries that header, a request it refused before asking any node included.
- `error.message` is one sentence. It names no node, address or connection error. The router's log line carries the cause under the same request id.

| Situation | HTTP status | `error.code` and sentence |
|---|---|---|
| a method the path is not served with, `DELETE` included | `405`, with `Allow` naming the methods the path is served with | `REQUEST_REFUSED` |
| `HEAD` of a path the chain serves with `GET` | the `GET`'s status and headers, with no body | none: the router sends the node a `GET` and returns its answer without the body. A path the chain's spec lists with a `HEAD` of its own is sent as a `HEAD` |
| any method on a path the chain serves with no method | `400` | `REQUEST_REFUSED`, `This path is not served.` |
| a request the router refuses for what it says: a body over the size limit, a header block over the read buffer, an API the chain's spec switches off, a path that cannot be read (a broken `%` escape, a backslash, or a segment that is `.` or `..` only once it is cut at its first `;` or NUL, or only once it is decoded one more time; a plain `.` or `..` segment is resolved, not refused), a `router-select-provider` name the router has no node for, only one of the two cross-validation headers or a bad value, a `router-providers-block` that excludes every node that could serve the request | `400` | `REQUEST_REFUSED` |
| the pinned node cannot be asked | `500` | `PROVIDER_UNAVAILABLE`, `The selected provider cannot be asked.` |
| no node can serve the request: none is left in the pool, or every node is switched off or too far behind the chain tip | `503` | `NO_PROVIDERS`, `No provider can serve this request.` |
| every node refused or dropped the connection, or no node gave an answer the router could pass back | `502` | `NO_PROVIDER_ANSWER`, `No provider answered this request.` |
| no node answered before the budget ended | `504` | `NO_PROVIDER_ANSWER`, `No provider answered this request within <timeout>.` |
| anything else, a failure the router did not expect | `500` | `ROUTER_FAULT`, `The router could not complete this request.` |

This describes routers built after v1.8.0. Up to v1.8.0, a method the chain's spec does
not declare gets `501`, and `DELETE` gets `204`. When no node answered, the reply is `502`,
or `504` for a timeout, with `{"error":"no answer from upstream: <kind>"}`. Every other
reply the router writes is `{"error":"{\"Error_GUID\":\"<guid>\",\"Error\":\"<reason>\"}"}`, where
`Error_GUID` matches the `Router-Guid` header: `400` for a `router-select-provider` name
the router has no node for, and `500` for any other refusal or router failure, a write's
`transaction status unclear` included.

## Example requests and replies

The router listens on `3360` in these examples. Bodies are shortened with `...`.

**A read.** The node's status and body reach the caller unchanged.

```bash
curl -i http://127.0.0.1:3360/cosmos/base/tendermint/v1beta1/blocks/latest
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"block_id": {...}, "block": {...}}
```

**A 404 that was retried.** The first node did not hold the transaction, so the router
tried a second node. Neither node held it, so the caller gets a 404, and
`Router-Retries: 1` counts the extra attempt.

```bash
curl -i http://127.0.0.1:3360/cosmos/tx/v1beta1/txs/<hash>
```

```http
HTTP/1.1 404 Not Found
Router-Retries: 1

{...}
```

**A write.** The router sends it to every eligible node at once and returns the reply of
the first node that accepts it. `router-fast-tx-participants` names the nodes it went
to. There is no `Router-Retries` header.

```bash
curl -i -X POST http://127.0.0.1:3360/cosmos/tx/v1beta1/txs \
  -H 'Content-Type: application/json' \
  -d '{"tx_bytes": "...", "mode": "BROADCAST_MODE_SYNC"}'
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
router-fast-tx-participants: [node-a node-b]

{"tx_response": {"code": 0, "txhash": "...", ...}}
```
