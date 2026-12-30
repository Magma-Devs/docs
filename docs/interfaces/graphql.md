---
title: "GraphQL interface"
description: "How Smart Router serves GraphQL: what it accepts and refuses, how it reads a node's reply, what a write returns, and what your client gets back."
---

# GraphQL interface

Smart Router serves GraphQL chains on a listener with `api-interface: graphql`. Today that is
Sui: mainnet (`chain-id: SUI`), testnet (`SUIT`) and devnet (`SUID`). This page covers what
the router accepts, what it refuses before calling a node, how it reads a node's reply, what a
write returns, and every reply the router writes itself.

!!! info "A node's reply reaches you unchanged"
    The router sends your request body to the node byte for byte. It passes the node's reply
    back as the node sent it, errors and `Content-Type` included. It only removes its own
    credentials from any text a node echoes back. One exception: an accepted write goes out with
    HTTP `200`, whatever status the node sent it under (see [Writes](#writes)). The router writes
    a reply itself only in the cases listed under [Replies the router writes](#replies-the-router-writes).

## Calling the endpoint

| | |
| --- | --- |
| Method | `POST`, any path, with a JSON object body: `query`, and optionally `operationName`, `variables`, `extensions` |
| `OPTIONS` | `204` |
| Any other method (`GET`, `PUT`, `PATCH`, `DELETE`, `HEAD`) | `405` with `Allow: POST`. No node is called. A `GET` on the health path (`/router/health` by default) is the health check. |
| Batch (a JSON array body) | Refused with `400`. No node is called. |
| Subscription | Refused with `400`. No node is called. |
| Upstream url | The node's full GraphQL endpoint, path included. See [The config file](../configuration/config-file.md). |

```bash
curl -s http://127.0.0.1:<port>/graphql \
  -H 'content-type: application/json' \
  -d '{"query":"{ chainIdentifier epoch { epochId } }"}'
```

## Requests the router refuses

The router checks every request before it calls a node, in the order below. The first check
that fails refuses the request, and no node is called.

| Refused when | Reply |
| --- | --- |
| A body key (`query`, `operationName`, `variables`, `extensions`) is repeated, or differs from one only by letter case | `400`, `REQUEST_REFUSED` |
| The body is not a JSON object (an array, or not JSON); `query` or `operationName` is not a string; `variables` is not an object; `query` is missing or empty | `400`, `REQUEST_REFUSED` |
| The query is nested more than 256 levels | `400`, `REQUEST_REFUSED` |
| `query` does not parse | `400`, code `GRAPHQL_PARSE_FAILED` |
| One document holds a mutation beside another operation (a query or a subscription) | `400`, `REQUEST_REFUSED`, `Router-Write-Outcome: not_sent` |
| The document has several operations and no `operationName`; `operationName` is not in the document; the operation is a subscription | `400`, `REQUEST_REFUSED` |
| The operation has more than 300 root fields once its fragments are expanded, or nests fragments more than 32 levels; a fragment is cyclic or undefined | `400`, `REQUEST_REFUSED` |
| A mutation has more than one root field (`__typename` not counted) | `400`, `REQUEST_REFUSED`, `Router-Write-Outcome: not_sent` |
| [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) names a node this router does not have | `400`, `REQUEST_REFUSED`. On a write, also `Router-Write-Outcome: not_sent` |

## How the router reads your request

The router reads a request the way the GraphQL node will run it, so that routing, compute
units, caching and metrics match what the node does.

- **Write or read.** A document that holds any mutation is a write, whatever `operationName`
  selects. On Sui, `executeTransaction` is the write; `simulateTransaction` is a read.
- **Method names** are the root fields of the selected operation, after `@skip` and `@include`
  are applied. A field repeated under one response key counts once.
- **Variables.** A variable's declared default applies when the request does not send it.
- **Checkpoint.** On Sui, a checkpoint argument pins the read only as a whole number. A string
  such as `"100"` is not a pin.

## How the router reads a node's reply

A GraphQL node usually answers HTTP `200` and puts any failure inside the body, in an `errors`
list. So the router reads the body to decide what the reply means: an answer, an error in your
request, or a node that could not serve it. The first row that matches decides.

*Counts against the node* means the reply is evidence the node is broken. It advances the
node's consecutive-failure count (see [`--bench-after`](../reference/cli.md)).

| Reply | Read as | Asked on another node? | Counts against the node? |
| --- | --- | --- | --- |
| A write whose `executeTransaction` ran (it has `effects`), under any HTTP status | Accepted (see [Writes](#writes)) | No | No |
| HTTP `429` | Node rate limited | Yes, and the node is held off | No |
| HTTP `401`, `402`, `403` | The node refused the router (credentials, plan) | Yes | No |
| A `2xx` that is not a GraphQL reply: `{}`, `{"data": null}` with no errors, `errors: []` with no data, a gateway's `{"error": ...}` or a JSON-RPC envelope, a body that is not JSON | Node fault | Yes | Yes |
| `GRAPHQL_VALIDATION_FAILED`, `BAD_USER_INPUT`, `GRAPHQL_PARSE_FAILED` | An error in your request | No, returned as is | No |
| `INTERNAL_SERVER_ERROR`, `UNAVAILABLE`, `REQUEST_TIMEOUT`, `DEADLINE_EXCEEDED` | Node fault | Yes | Yes |
| `RESOURCE_EXHAUSTED` with no `path` | Node rate limited | Yes, and the node is held off | No |
| `FEATURE_UNAVAILABLE` | The node cannot serve this | Yes | No |
| Any other error inside a `2xx`: no code, a code no row knows, `RESOURCE_EXHAUSTED` with a `path` | Unknown | Yes | No |
| A `2xx` with `data` and no errors | Answer | No | No |
| `501`, or any other `4xx` with no GraphQL body (`400`, `409`, `413`, `422`, ...) | The node cannot serve this | Yes | No |
| `404`, `405`, a redirect (`3xx`), `408`, any other `5xx`, a timeout, a dropped connection | Node fault | Yes | Yes |

`GRAPHQL_PARSE_FAILED` from a node is an error in your request: the node's parser is stricter
than the router's, so every node refuses the same query. Under a status outside `2xx`, an error
that no row above decides is read by its status, as in the last two rows.

A fault read from an `errors` list counts against the node only once another node answers the
same request. When every node fails a read the same way, no node is counted for it.

A chain can name messages that mean something else. Those chain rows come before the rows
above. On Sui:

| Sui reply to a read | Read as | Asked on another node? | Counts against the node? |
| --- | --- | --- | --- |
| `BAD_USER_INPUT` `Checkpoint <N> in the future`, `Request is outside consistent range` or `Page size of <n> exceeds max of <max>`; `INTERNAL_SERVER_ERROR` `Checkpoint in the future` | The node is behind, or set lower than the request needs | Yes | No |
| On `simulateTransaction`, an error saying an input object is not found | The node has not applied your last transaction yet | Yes | No |
| `GRAPHQL_VALIDATION_FAILED` for one of the node's own limits (`Query nesting is over ...`, `Page size is too large: ...` and the like), or for a field, argument, type or enum value its server version does not have | This node's limit or version | Yes | No |
| `REQUEST_TIMEOUT` | The node's own query timeout | Yes | No |
| `RESOURCE_EXHAUSTED` with a `path` and `Exceeded the maximum number ...` | This node's per-request limit | Yes | No |
| `RESOURCE_EXHAUSTED` with any other `path` | A limit in the on-chain data: an error in your request | No, returned as is | No |
| `FEATURE_UNAVAILABLE` for filtering by both emitting module and event type | No node supports it: an error in your request | No, returned as is | No |
| An error with no code that cannot read a cursor (`Failed to parse "String": Invalid Base64 ...`) | A cursor another server version wrote | Yes | No |
| An error with no code that cannot read an argument (`Failed to parse "<type>": ...`), names an undefined variable or an unknown operation, or has the wrong input type | An error in your request | No, returned as is | No |

An error code that is missing or written as a number counts as no code, and a code no row knows
reads as unknown. Either way the reply is still read.

**Partial replies.** When a reply has both `data` and `errors`, each error is read on its own.
The router asks another node if any error is not an error in your request. Otherwise you get
the reply as is. A partial reply is never cached.

**Nulls are answers.** A `null` field is the node's answer and is never turned into an error.
One Sui exception: a `null` from `transaction` or `transactionEffects` looked up by digest makes
the router ask one more node. If that node does not hold the transaction either, or fails, you
get the `null` as an answer, and it is never cached. A node that is behind may not hold a
transaction yet.

**`router-identified-node-error`** marks every reply that is not a clean answer. A transaction
that failed on chain (`effects.status` is `FAILURE`) ran and paid gas, so it is an answer and
carries no such header.

**When every node fails a read**, you get one of the nodes' own replies. If every node answered
`429`, you get a `429` with its `Retry-After`. If one node answered `503` with a body and the
others `429`, you get the `503` and its body. The router writes its own reply only when no node
sent any reply at all.

## Writes

A write (an `executeTransaction` mutation on Sui) is sent once to each node it goes to: every
eligible primary, or one node when you [pin](../api/directives.md#pin-to-a-specific-node) it
(see [Writes on every interface](index.md#writes-on-every-interface)). It is never sent again,
never cached and never hedged, including when every node answered `429`. The first copy a node
accepts answers you, with HTTP `200` and the copy's body as is, even when that copy came back
inside a `429` or a `5xx`.

Every reply to a write carries `Router-Write-Outcome`, and `Router-Tx-Hash` when the router can
compute the transaction digest from your request. A refusal in
[Requests the router refuses](#requests-the-router-refuses) carries it only where that table
says so. A mutation that sends no transaction (only `__typename`, or an `executeTransaction`
that `@skip` or `@include` leaves out) carries neither: you get the node's reply as is.

Each copy's reply gets an outcome. The first row that matches decides.

| A node's reply to its copy | Outcome |
| --- | --- |
| `executeTransaction` ran, under any HTTP status: it has `effects`, whether `SUCCESS` or `FAILURE`; or you did not select `effects`; or an error points below the field | `accepted` |
| HTTP `401`, `402`, `403` | `rejected` |
| HTTP `429`: a gateway can throttle after it passed the write on | `unknown` (it may have run) |
| The node refused it before it reached the network (bad transaction bytes or signature, an error in the query, a node that takes no writes, the node's own limit or version); `RESOURCE_EXHAUSTED` with no `path` (a quota) | `rejected` |
| No connection was made | `not_sent` |
| Anything else: a timeout, a `5xx`, a `2xx` that is not a GraphQL reply, an error with no code, `effects: null`, the network refusing it after submission (`Invalid argument: ...`), an object locked by another transaction | `unknown` (it may have run) |

Across the copies, the strongest outcome wins: `accepted`, then `unknown`, then `rejected`, then
`not_sent`. A `rejected` write gets a node's refusal as is, status included. A `not_sent` write
gets the router's own `502` (see [Replies the router writes](#replies-the-router-writes)).

### When the outcome is unknown

If no copy was accepted and at least one may have run, you get HTTP `200` with the router's own
GraphQL error, and `Router-Write-Outcome: unknown`:

```json
{
  "errors": [{
    "message": "Status unknown - this transaction may have been broadcast. Look up <digest> before signing anything new. Re-sending the same signed bytes is safe. If you replace it, reuse the same input objects.",
    "extensions": {
      "guid": "<same as the Router-Guid header>",
      "write_outcome": "unknown",
      "tx_hash": "<digest>"
    }
  }]
}
```

The status is `200` so that a client's retry logic does not send the write again on its own.
When the router cannot compute the digest, `tx_hash` and `Router-Tx-Hash` are absent and the
message says how to find the transaction without it.

!!! warning "On `write_outcome: unknown`, look the digest up before you sign again"
    One node may have submitted the transaction even though no node confirmed it. If your client
    treats this reply as a failure and signs a new transaction with fresh coins, it can pay twice.
    Look up `tx_hash` first. If the transaction is there, stop. Re-sending the same signed bytes
    is safe. The reply is a `200` with no `data`, so check `errors` or `Router-Write-Outcome`
    rather than the HTTP status.

## Replies the router writes

When the router refuses a request or speaks for itself, you get one GraphQL error, with
`Content-Type: application/json` and no `data` key. The one exception is the last row of the
table below.

```json
{"errors":[{"message":"<plain text>","extensions":{"code":"<code>","guid":"<guid>"}}]}
```

`extensions.guid` equals the `Router-Guid` header. `extensions.code` is `GRAPHQL_PARSE_FAILED`
for a query that does not parse, `REQUEST_REFUSED` for any other refusal, and
`NO_PROVIDER_ANSWER` when no node answered. The reply to a write whose outcome is unknown carries
`write_outcome` and `tx_hash` instead of `code`.

| Case | Status | `extensions.code` |
| --- | --- | --- |
| A query that does not parse | `400` | `GRAPHQL_PARSE_FAILED` |
| Any other refusal before a node is called | `400` | `REQUEST_REFUSED` |
| A method other than `POST` or `OPTIONS` | `405`, `Allow: POST` | `REQUEST_REFUSED` |
| A write whose outcome is unknown | `200` | None. `write_outcome: unknown`, and `tx_hash` (see [When the outcome is unknown](#when-the-outcome-is-unknown)) |
| A write no copy of which made a connection | `502` | `NO_PROVIDER_ANSWER`, with `write_outcome: not_sent` and `tx_hash` |
| A read no node sent any reply to (connection refused or dropped) | `502` | `NO_PROVIDER_ANSWER` |
| A read every node timed out on | `504` | `NO_PROVIDER_ANSWER` |
| No node can take the request | `500` | None. The body is `{"error": "..."}`, not a GraphQL document. A write also gets `Router-Write-Outcome: not_sent`. When [`router-select-provider`](../api/directives.md#pin-to-a-specific-node) names a node the router cannot use for the request, the text in it is `{"Error_GUID":"<guid>","Error":"<sentence>"}`: the request id and the router's sentence alone, such as `Selected provider not available`, as gRPC answers it. |

On a read, a `429` from a node's vendor is a node reply, and reaches you as the node sent it.

## Caching

The router caches a read only when it is a clean answer that every node would give: no errors,
no root field that is `null` or `[]`. It never caches:

- writes;
- a reply with any error, partial replies included;
- a `null` or `[]` root field;
- introspection (`__schema`, `__type`) and, on Sui, `simulateTransaction` and `serviceConfig`,
  because the answer depends on the version or state of the node that runs it.

A field that carries no block, such as `chainIdentifier`, next to a read of the latest data
keeps the request a "latest" read, cached under the
[latest-block rules](../deployment/cache/index.md).

## Node health

A GraphQL node is held off, taken out and brought back by the same rules as on every other
interface. A head poll counts as healthy only when it is a clean answer: a poll answered `200`
with an error, or with no usable head, is a failed poll. A rate limit on a head poll slows that
poll only and does not hold off your requests to the node.
