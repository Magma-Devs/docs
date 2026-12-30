---
title: "Primary and backup nodes"
description: "How the primary and backup tiers relate: when a backup gets traffic, when traffic returns to the primaries, add-ons only a backup serves, and what the caller gets when neither tier can serve."
---

# Primary and backup nodes

Smart Router has two tiers of upstream nodes:

- **Primaries**, under `direct-rpc`, serve all traffic.
- **Backups**, under `backup-direct-rpc`, are an emergency fallback. A request reaches a backup only when **no primary can take that request**, or as a read's [deciding attempt](#the-deciding-attempt).

The tier is chosen again on every request and on every attempt inside a request. Nothing switches a router "over to backup": the next request starts with the primaries again. What does carry over between requests is the state of each node: whether it is blocked, switched off after repeated failures, or held off after a rate limit.

```yaml
direct-rpc:                     # primaries: all traffic
  - name: "own-node"
    chain-id: "ETH1"
    api-interface: "jsonrpc"
    node-urls:
      - url: "https://eth.internal.example:8545"

backup-direct-rpc:              # backups: only when no primary can take the request
  - name: "paid-provider"
    chain-id: "ETH1"
    api-interface: "jsonrpc"
    node-urls:
      - url: "https://eth-mainnet.paid.example/v2/KEY"
```

Every listener needs at least one primary for its chain and interface. A router with backups but no primaries does not start.

## When a backup gets traffic

For each attempt, the router first picks from the primaries. A primary drops out of that pick for any of the reasons below. When every primary has dropped out, the attempt goes to a backup.

| A primary is... | Does that move the attempt to a backup? |
|---|---|
| already asked by this request (answered with an error, or still running) | **Yes**, once every primary has been asked |
| not yet asked by a read that makes its [deciding attempt](#the-deciding-attempt) after asking primaries only | **Yes**, when a backup can take it |
| blocked, because every one of its URLs was switched off after repeated failures | **Yes** |
| missing the add-on or extension the request needs (for example `debug` or `archive`) | **Yes**, on the first attempt. See [Methods only a backup serves](#methods-only-a-backup-serves) |
| behind the chain tip, for a request at `latest` | **Yes** |
| excluded by the caller with `router-providers-block` | **Yes** |
| not connected, or at its session limit | **Yes** |
| **rate-limited (held off after a `429`)** | **No.** A held-off primary is skipped only while another primary is ready. When every primary is held off, the one whose hold-off ends soonest is used. See [Rate-limited upstreams](retry.md#rate-limited-upstreams) |
| **slow** | **Not directly.** After the [per-attempt window](timeout.md) the router asks the next primary while the slow attempt keeps running. A backup is asked only once every primary is busy on the request |
| named by `router-select-provider` | **No.** The named node answers, or the request fails. With `router-select-provider-allow-retry: true`, the named node gets the first attempt, and if it fails, the retry goes through normal selection and can reach a backup. From v1.8.6 the name can be a backup's own. See [Pinning](#pinning) |

A URL is switched off after `--bench-after` consecutive failures (default `50`). A provider is blocked when all of its URLs are switched off. Only failures that are the node's fault count: a rate limit, an unsupported method or a caller mistake does not. A read's fault that comes in the node's own error document, or on REST a redirect the router does not follow or a 2xx that is not JSON, counts only once another node answers the same request (see [The deciding attempt](#the-deciding-attempt)).

### Errors: the retry limit can end a request before any backup

A request stops when it has seen more than `--set-relay-retry-limit` errors (default `3`), counting errors from every node, rate limits included. The limit does not know a backup is still untried. So when every primary fails at the same time, a backup is reached only if the limit allows as many errors as there are primaries, or through a read's [deciding attempt](#the-deciding-attempt):

| Primaries | All fail fast (5xx, refused connection, node error), default limit `3` |
|---|---|
| 1 to 3 | the backup is asked next and can answer |
| 4 or more | **the request stops after the fourth error.** No backup is asked, unless the request is a read that makes a [deciding attempt](#the-deciding-attempt). The caller gets a primary's answer as is, or the router's `502` when no primary answered (see [What the caller gets](#what-the-caller-gets-when-neither-tier-can-serve)) |

This is how the router is designed: the limit bounds how much one request costs. It changes once the failing primaries are blocked. A blocked primary is not selected at all, so later requests go straight to the backups. That takes `--bench-after` failures per URL.

If you run four or more primaries and want an error burst to reach the backups right away, raise `--set-relay-retry-limit` to at least the number of primaries. Each extra retry is one more upstream call.

A non-retryable error, such as `execution reverted` or a malformed request, ends the request at once on any tier. See [Retry](retry.md#whats-retryable).

#### The deciding attempt

Some of a node's faults come in its own error document: a JSON-RPC or Tendermint RPC error object such as `{"code":-32603,"message":"internal error"}`, a REST JSON object such as a `500` with `{"code":2,"message":"internal error"}`, or a GraphQL `errors` list. A fault is an error that counts against the node. Each interface's page says which replies do: [JSON-RPC](../../interfaces/jsonrpc.md#how-the-router-reads-a-json-rpc-reply), [Tendermint RPC](../../interfaces/tendermintrpc.md#how-the-router-reads-a-tendermint-rpc-reply), [REST](../../interfaces/rest.md#how-the-router-reads-a-rest-reply), [GraphQL](../../interfaces/graphql.md#how-the-router-reads-a-nodes-reply). An error object that does not count against the node, such as `-32601` (method not found), is not a fault. On a read, a fault in the node's own error document counts toward `--bench-after` only once another node answers the same request. On REST, two more read faults wait the same way: a [redirect the router does not follow](../../interfaces/rest.md#redirects), and on a chain that declares `plain_text`, a [2xx that is not JSON](../../interfaces/rest.md#a-2xx-that-is-not-json). When no node answers, none of them is counted.

When every error of a read is a fault that waits this way, the read does not stop where the retry limit or the 10-attempt ceiling would stop it. It makes one more attempt, its deciding attempt, if a node it has not asked could take it. This holds at `--set-relay-retry-limit 0` too.

- **Where it goes.** To a backup when the read has asked primaries only, even if a primary is still unasked. Otherwise to another node the read has not asked.
- **How long the caller waits.** At most one [per-attempt window](timeout.md). No other attempt goes out beside it or after it.
- **What the caller gets.** If the deciding attempt answers within the window, the caller gets that answer, and the errors before it count against their nodes. If it fails, or does not answer within the window, the caller gets one node's error, picked as when every node fails (see [What the caller gets](#what-the-caller-gets-when-neither-tier-can-serve)). When the caller is answered at the window, the request's `relay_end` log line has `stop_reason=DecidingAttemptUnanswered`.
- **After the reply.** A deciding attempt the caller stopped waiting for runs on to its own budget. Its late answer does not reach the caller, but it still counts the errors before it. If it runs out of budget, that counts against its node, as for any attempt. One deciding attempt runs at a node at a time: while one runs there, other reads send theirs elsewhere or make none.

So with four primaries that answer `-32603` and a backup that works, a read whose deciding attempt reaches the backup gets the backup's answer, and each primary's URL is switched off after `--bench-after` such reads. A read that finds another read's deciding attempt still running at the backup makes none, and gets a primary's error. When every node of both tiers fails the same way, each read costs one more call and at most one more window, and no node is counted.

A read makes no deciding attempt once it has met an error that is not a fault, such as a rate limit, method not found or a node that does not hold the data, or a fault the router counts at once, such as a refused connection, or a `502` or `504` on JSON-RPC, Tendermint RPC or REST, whatever its body. Writes, gRPC reads, [pinned](#pinning) and [cross-validated](#cross-validation) requests, batches while batch retries are off, and a REST broadcast the chain's spec does not list make none either.

Up to v1.8.0, such a read stopped at the limit, and only a fault in a GraphQL `errors` list waited for another node's answer: a fault in a JSON-RPC, Tendermint RPC or REST error document counted at once.

### Quiet nodes: the window and the budget

A primary that never answers is not an error, so it does not count against the retry limit. Instead, attempts go out one per-attempt window apart, and a backup is asked after every primary has had its window:

```
t = 0       primary 1   (quiet, keeps running)
t = 1 × W   primary 2   (quiet, keeps running)
t = 2 × W   primary 3   (quiet, keeps running)
t = 3 × W   backup 1    answers
```

For `N` primaries and a window `W`, a backup answers about `N × W` after the start, **if that is still inside the request's budget**. `W` depends on the method and on `--min-relay-timeout` (see [Timeout](timeout.md#the-two-timeouts)). A method under 50 CU that is not hanging or stateful has a budget of `--default-processing-timeout`, `30s` by default. For `eth_getBalance` (20 CU) and three quiet primaries:

| Install | `--min-relay-timeout` | `W` | What the caller gets |
|---|---|---|---|
| Router flags at their defaults | `1s` | `2s` | the backup's answer, after about 6 seconds |
| [Helm chart](../../deployment/kubernetes.md#the-helm-chart) values at their defaults | `10s` | `10s` | an error after 30 seconds. The budget runs out at the backup's turn, so no backup is asked (see [What the caller gets](#what-the-caller-gets-when-neither-tier-can-serve)) |

On a chart install, a method under 50 CU reaches a backup only while at most two primaries are quiet, after about 10 or 20 seconds. With three or more primaries, lower the chart's `minRelayTimeout`.

Keep `N × W` below the budget. A caller can also shorten the window for one request with [`router-relay-timeout`](timeout.md#the-header-override).

### Writes and batches

- **A write** (for example `eth_sendRawTransaction`) is sent to every primary at once. Backups are added to that broadcast only with `--stateful-to-backup`, which is off by default. Without the flag, a write still goes to a single backup when no primary can be selected at all. With `--strategy cost` there is no broadcast: the write goes to one node.
- **A JSON-RPC batch** gets no retry and no failover by default (`--disable-batch-request-retry`). It can still be served by a backup on its first attempt, when no primary can take it. See [Batch requests](retry.md#batch-requests).

## When traffic goes back to the primaries

Because the tier is chosen per request, traffic returns to a primary as soon as that primary can be selected again:

| What took the primary out | When it comes back |
|---|---|
| it was busy or failed on one request | at once: the next request starts with the primaries |
| its URLs were switched off after repeated failures | the background prober (every `--probe-loop-interval`, default `5s`) switches a URL back on after 3 healthy probes in a row. The URL then gets a short trial: 3 new failures switch it off again, not another 50 |
| it was rate-limited | when the hold-off expires (30 seconds at first, doubling for repeated `429`s), or as soon as it answers a request |
| it was behind the tip | when its block moves forward |
| it failed a spec check | when a retry finds the checks it failed passing. The first retry comes 30 seconds after the failure, and the wait doubles on each failed retry, up to 15 minutes (`--verification-retry-delay`, `--verification-retry-max-delay`). See [Spec verification failures](../../reference/metrics.md#spec-verification-failures) |

Each chain also re-checks every node in a full verification pass on its own schedule (`--verifications-interval`, default `15m`, plus up to `--verifications-jitter`, default `2m`), independent of epoch boundaries. A blocked node is let back in only when its probe passes.

Among backups, the [node selection](../projects/selection-policies.md) optimizer picks one per attempt, so a retry asks a different backup. While the primaries are healthy, backups get no client traffic. The exceptions are writes with `--stateful-to-backup` and [read-your-writes](#cache-and-read-your-writes) reads. The prober still checks backups in the background.

## Methods only a backup serves

A common setup puts an expensive archive or debug node only in the backup tier, so ordinary traffic stays on your own nodes. Declare the add-on on the backup's URL:

```yaml
backup-direct-rpc:
  - name: "paid-archive"
    chain-id: "ETH1"
    api-interface: "jsonrpc"
    node-urls:
      - url: "https://eth-archive.paid.example/v2/KEY"
        addons: ["archive", "debug"]
```

The router's list of supported add-ons is built from both tiers. When no primary declares an add-on, a request that needs it skips the primaries and goes **straight to a backup that declares it, on the first attempt**. No primary has to fail first.

| Request | Where it goes |
|---|---|
| an add-on method only the backup declares, for example `debug_traceTransaction` | the backup, on the first attempt |
| a read of an old block, deeper than the spec's archive rule (the router adds `archive` itself) | the backup, on the first attempt |
| a request with [`router-extension: archive`](../../api/directives.md#override-the-extension) | the backup, on the first attempt |
| an ordinary request | the primaries |

Once an attempt has gone to an archive node, the request is never downgraded. If the archive backup fails, the retry goes to another archive node, or the request ends with the archive node's error. A switched-off archive backup is lent to the request as a [last chance](#what-the-caller-gets-when-neither-tier-can-serve) rather than skipped.

!!! warning "When the archive backup is not in rotation"
    The router decides that `archive` is offered from the config file, before it checks the nodes. If the only node tagged `archive` is out of rotation, because it was unreachable at startup or failed its archive check, an archive request is answered by an ordinary primary:

    - A request with `router-extension: archive` gets that answer with `Router-Extension-Unavailable: archive`. The router does not cache it. Before v1.6.8 it carried no header and was cached.
    - A deep-block read that the router sent to archive on its own gets the pruned node's error or an empty result, with no header.

    Run `smartrouter health --include-backup` after each deploy to confirm the archive backup passed its checks.

Things to know about this setup:

- **The router adds `archive` only when it can read the block.** Methods that name a block or transaction by hash, such as `eth_getTransactionReceipt` or `debug_traceTransaction`, and [EIP-1898](https://eips.ethereum.org/EIPS/eip-1898) `{"blockHash": …}` block objects are not routed to archive automatically. Send `router-extension: archive` for those.
- **An archive backup still takes ordinary failover traffic.** When every primary is out, a plain request can be served by any backup, including the archive one. For an add-on collection such as `debug` you can prevent that with `standalone-addons: true` on the URL: that URL then serves only its add-ons. `standalone-addons` has no effect on `archive`, because `archive` is an extension of the normal API rather than a separate set of methods.
- **Check that the backup passed its checks.** Backups are verified at startup the same way primaries are, add-on by add-on. A backup that fails its `archive` or `debug` check does not serve that add-on. Run `smartrouter health <config> --include-backup` (without `--include-backup`, `health` checks primaries only).
- **When no node in either tier declares an add-on**, a request for it fails and no node is contacted. On JSON-RPC, Tendermint RPC and REST the reply is `503` with the router's `NO_PROVIDERS` error (see [What the caller gets when neither tier can serve](#what-the-caller-gets-when-neither-tier-can-serve)). The router's log line, and a gRPC client's error, say `No Providers For Addon`. Routers up to v1.8.0 answer `500` and `No Providers For Addon`. When no node declares the `archive` extension, the request is served by an ordinary node, and a caller who asked for it with `router-extension` gets `Router-Extension-Unavailable: archive` on the reply.

## What the caller gets when neither tier can serve

The reply depends on whether any node answered:

- **A node answered.** The caller gets that node's answer as is: its HTTP status, its body, and its `Content-Type`. The router adds nothing to the body. The request id is in the `Router-Guid` header.
- **No node answered.** The router replies with its own error: `502` or `504`. The request id is in the `Router-Guid` header and also in the body, at `error.data.guid`.
- **A write that no node served.** On JSON-RPC and Tendermint RPC, the reply can differ from a read's. See the write rows in the table.
- **An EVM transaction send that a node already holds.** A node's `already known` answer counts as accepted, and the caller gets it instead of the other nodes' errors. See [A write a node holds is accepted](#a-write-a-node-holds-is-accepted).

Both kinds of reply carry the usual [response headers](../../api/directives.md#response-headers), and `Router-Provider-Address` names every node asked. A request that reached no node at all, such as one no node can serve, carries them too, but has no `Router-Provider-Address`, because no node was asked. Its request id is in the `Router-Guid` header and in the body.

These are JSON-RPC replies, and Tendermint RPC's are the same. REST and GraphQL return the same statuses for a read, except that GraphQL answers a request no node can take with `500`, and pass a node's answer through the same way. GraphQL and gRPC return the router's own errors in their own error format, and REST uses its own error object: see [Replies the router writes](../../interfaces/rest.md#replies-the-router-writes). For a write, the write rows differ by interface, and REST's are in [On REST](#on-rest).

| Situation | HTTP status | Body |
|---|---|---|
| every node answered with a node error inside HTTP 200 | `200` | the node's error, unchanged. `router-identified-node-error: true`. An `already known` answer to an EVM transaction send is the exception: see the next row |
| a JSON-RPC EVM transaction send that a node answered `already known` inside HTTP 200, whatever the other nodes answered | `200` | that node's answer as is, with `Router-Write-Outcome: accepted` and `Router-Tx-Hash`, and no `router-identified-node-error`. It wins over a `nonce too low` that came back first, a `5xx`, a `429`, and a node that never answered |
| every node answered with an HTTP error status, such as `500` or `503` | the node's status | the node's body as is, whether JSON, HTML or empty, with the node's `Retry-After` when it sent one. An answer whose body the router cannot decode is not forwarded: see the next rows and [Upstream response headers](../../api/directives.md#upstream-response-headers) |
| every node was rate-limited (`429`) | `429` | the node's body as is, with the node's `Retry-After` as it came. A `429` whose body the router cannot decode goes back with its `Retry-After` and no body |
| every node answered with an error status other than `429`, in a body the router cannot decode | `502`, and on GraphQL `500` for a `4xx` or a `501` | the router's `NO_PROVIDER_ANSWER` error. An answer the router cannot decode cannot be checked, so it is never forwarded |
| some nodes were rate-limited and the others answered with an error status | the error status, or `429` when the others answered `401`, `402` or `403` | that node's body as is. An error beats a rate limit: one `503` next to two `429`s is the `503`. A rate limit beats a refusal of the router's key: one `429` next to a `403` is the `429` |
| every node refused or dropped the connection | `502` | the router's error `-32093` (`NO_PROVIDER_ANSWER`): `No provider answered this request.` |
| no node answered before the budget ended | `504` | `-32093` (`NO_PROVIDER_ANSWER`): `No provider answered this request within <budget>.` |
| a JSON-RPC or Tendermint RPC write that may have reached a node: a node was silent, the connection broke after the send, or the answer was a `5xx`, a `429` or not JSON-RPC at all. An EVM transaction send that a node answered `already known` inside HTTP 200 is the exception: see the `already known` row | `200` | the router's error `-32096` (`OUTCOME_UNKNOWN`): `Status unknown - this transaction may have been broadcast. …`, with `Router-Write-Outcome: unknown` and, when the router can compute it, `Router-Tx-Hash`. Look the transaction up before you sign a new one |
| a JSON-RPC or Tendermint RPC write that every node refused with `401`, `402` or `403` | the node's status | the node's answer as is, with `Router-Write-Outcome: rejected` |
| a JSON-RPC or Tendermint RPC write that never left the router: no node could be selected, the pinned node cannot be asked, or every connection was refused | `200` | the router's error, for example `No provider answered - this transaction was not sent.`, with `Router-Write-Outcome: not_sent` |
| no node could be selected at all | `503` | `-32092` (`NO_PROVIDERS`): `No provider can serve this request.`, with `Router-Guid` and no `Router-Provider-Address` |
| an add-on no node declares | `503` | the same `-32092` (`NO_PROVIDERS`) reply. The router's log line says `No Providers For Addon` |
| an extension no node can serve (`router-extension: archive`) | `200` | an ordinary node's answer, with `Router-Extension-Unavailable` |

Before it gives up on blocked nodes, the router lends one switched-off URL to the request as a last chance: blocked primaries first, then blocked backups. So when everything is blocked, the caller usually gets that node's own answer or error rather than the router's `NO_PROVIDERS` reply.

Routers up to v1.8.0 answer the `502` and `504` rows with `-32000` and `no answer from upstream: <cause>` or `no answer from upstream within <budget>`, and a request no node could be selected for, or an add-on no node declares, with `500` and `No pairings available.` or `No Providers For Addon …`.

**No header says that a backup served a reply.** `Router-Provider-Address` names the node, so to see a backup you have to know which names are backups. When the request was retried, the header lists every node asked, in order, and the node whose answer was returned is last. When no node answered, it lists the nodes asked. See [Observability](#observability).

### A write a node holds is accepted

A JSON-RPC `eth_sendRawTransaction`, or one of its variants such as `eth_sendRawTransactionSync`, goes to every node at once, like any write. It must be sent alone, not in a batch. It is accepted when a node shows that it holds the transaction:

- **The node served it.** Its answer holds the transaction's hash, or a receipt for the sync variants.
- **The node answered that it already has it,** inside HTTP 200: `already known` (geth, Erigon), `AlreadyKnown` (Nethermind) or `Known transaction` (Besu). The transaction may have reached that node through another node's copy of this write.

An accepted write wins over every other answer. A `nonce too low` that came back first, a `5xx`, a `429`, a `403`, a timeout and a node that never answered all lose to it. The first node that serves the write ends the wait. An `already known` answer does not: the router waits for the other nodes, so a node that serves the write later is the one returned, and a node that never answers keeps the reply waiting until the budget ends.

The caller gets the accepting node's answer as is, with two headers:

- `Router-Write-Outcome: accepted`;
- `Router-Tx-Hash`: the keccak-256 hash of the signed bytes. The router does not compute the hash of a ZKsync EIP-712 transaction, so there the header carries the hash the node returned. When that node answered `already known` instead, there is no hash, and the header is left out.

An `already known` answer comes back without `router-identified-node-error`, because the write did not fail.

What is not accepted:

- **`already known` under any other HTTP status.** It is read by its status, so the write's outcome is unknown.
- **A write every node answered `nonce too low`.** It returns the node's answer as is, with no `Router-Write-Outcome`.
- **`eth_sendTransaction`, a batch, and other chains' "already have it" answers.** The other rows of the table apply to them.

Routers up to v1.8.0 never send `Router-Write-Outcome: accepted` on JSON-RPC and do not count `already known` as accepted.

### On REST

A node's answer reaches a REST caller as it does on JSON-RPC: its status, its body and its `Content-Type`. When the router answers a REST request itself, the body is one JSON error object, under statuses of its own: see [Replies the router writes](../../interfaces/rest.md#replies-the-router-writes).

A REST write goes to several nodes at once and is never sent again. The router reads each node's reply for what it says about the transaction, then answers with one outcome:

| Outcome | When | HTTP status | Reply |
|---|---|---|---|
| unknown | the write may have run on a node and no node accepted it: a node was silent, the connection broke after the send, or the answer was a `429`, a `3xx` the router does not follow, an HTML page, a `2xx` whose body is not valid JSON on a chain that declares `plain_text` (unless the list names the write), or a `4xx` or `5xx` that is neither a `401`, `402` or `403` nor a node's answer the last row names (a `404`, `405`, `408`, `409`, `410`, `451`, `500`, `502` or `503`, for example). Also when the node a `307` or `308` pointed to could not be reached, and when a node refused it (a `400`, or a refusal inside a `200` such as a Cosmos `account sequence mismatch`) while another node's copy may have run, because that copy may hold the transaction | `500` | the router's [error object](../../interfaces/rest.md#replies-the-router-writes) with `OUTCOME_UNKNOWN` and `Status unknown - this transaction may have been broadcast. Look up <hash> before signing anything new.` When the router has no hash for the chain, the sentence ends `Look up this transaction by the hash of your signed bytes before signing anything new.` Headers: `Router-Write-Outcome: unknown`, and `Router-Tx-Hash` when the router knows the hash. `error.data` also carries `write_outcome` and `tx_hash`. Look the transaction up before you sign a new one |
| rejected | every node refused it with `401`, `402` or `403`, whatever the body says | the node's status | the node's answer as is, with `Router-Write-Outcome: rejected` |
| not sent | the write never left the router: the pinned node cannot be asked, no node can serve it, the budget ran out before it was sent, or every connection failed before any byte was sent | `500`, `503`, `502` or `504`, as in [Replies the router writes](../../interfaces/rest.md#replies-the-router-writes) | the router's error object, with a sentence that ends `this transaction was not sent.`, and `Router-Write-Outcome: not_sent` |
| refused by the router | the request itself was refused before any node was asked: a `router-select-provider` name the router has no node for, or a `router-providers-block` that excludes every node | `400` | `REQUEST_REFUSED`, with `Router-Write-Outcome: not_sent` |
| the node's answer | a node accepted it; every node refused it and no node's copy may have run: with a status that says the request is wrong (`400`, `406`, `411` to `417`, `422`, `428` or `431`), with the chain's own answer under its status (such as Aptos's `507` `mempool_is_full`), or inside a `200`; or a node answered inside a `200` that it already holds the transaction (a Cosmos `tx already in mempool`, code 19), which is passed back even beside another node's `5xx` | the node's status | the node's answer as is, with no `Router-Write-Outcome` |

A REST write follows a redirect only when it is a `307` or `308` to the node url's own host or a subdomain of it: those resend the same method and body, so the node they point to answers for the write, and its answer is read as above. A write never follows a `301`, `302` or `303`, or a redirect to another site. See [Redirects](../../interfaces/rest.md#redirects).

The reply to a REST write never says "failed" when a copy may have run. "Unknown" asks you to look the transaction up, never to sign it again.

This describes routers built after v1.8.0. Up to v1.8.0, a REST write that no node accepted gets the router's `500` with `transaction status unclear` when a node may have run it, and one node's reply otherwise, never with `Router-Write-Outcome`.

## How failover works with other features

### Pinning

[`router-select-provider`](../../api/directives.md#pin-to-a-specific-node) names one node, a primary or, from v1.8.6, a **backup**. A backup you name is asked even while the primaries are healthy. A pin never falls through to another node, in either tier. The request fails, and no other node is tried, when the named node is blocked, is busy, or does not serve the request. A pin does not switch a blocked backup back on. When a name differs only in letter case from a primary and from a backup, and is spelled like neither, the request fails too. Up to v1.8.5 a backup cannot be pinned: naming one fails the request the same way.

On JSON-RPC, Tendermint RPC and REST such a failure is `500` with the router's `PROVIDER_UNAVAILABLE` error, `The selected provider cannot be asked.` The router's log line names the cause: `Selected provider not available`, `Selected provider cannot be retried` (a busy node) or `Selected provider name matches more than one provider`. Routers up to v1.8.0 put that sentence in the reply. A JSON-RPC or Tendermint RPC write that fails one of these ways gets `200` with `Router-Write-Outcome: not_sent` instead, because it was never sent. A REST write keeps the `500` and also carries `Router-Write-Outcome: not_sent`. A name the router has no node for gets `400` and `REQUEST_REFUSED`, `Selected provider is not configured.`

What happens once the named node is asked depends on the headers:

- **`router-select-provider` alone.** The named node answers, or the request fails. Its error goes back to the caller as is, with no `Router-Retries` header. If it stays silent, the caller gets `504` when the budget ends. Nothing is sent to another node, so a backup is asked only when it is the node you named.
- **With `router-select-provider-allow-retry: true`.** The pin covers the first attempt only. If the named node returns an error or is slow, the retry or hedge goes through normal selection: the other primaries first, then the backups.

A [sticky](#sticky-sessions) request behaves like `router-select-provider` alone, with or without `router-select-provider-allow-retry`.

### Sticky sessions

A [sticky session](../sticky-sessions.md) binds a session to a **primary**. Backups are never bound. A sticky request is answered by its node or fails with that node's error. It is never retried or hedged on another node, in either tier.

- When the bound primary answers with an error, or is busy (no free session or connection), the request fails. The session keeps its node.
- When the bound primary is removed from the config or blocked, the next request binds the session to another primary, and the session stays there. With `--shared-state`, every router pod follows.
- With `--shared-state`, a session also leaves a primary that is down before that primary is blocked: after three requests in a row failed on one pod and the primary's last health poll failed too. See [When the session's node is gone or down](../sticky-sessions.md#when-the-sessions-node-is-gone-or-down).
- When no primary is left, sticky requests are served by the backups **without** a binding. Two calls in the same session can land on different backups.
- After the primaries recover, the next sticky request is bound to a primary again. With `--shared-state` it is the same one as before, if that primary is back before the binding expires. Otherwise it may be a different one.

Up to v1.8.7, a binding shared with `--shared-state` is kept even when its primary is removed or down: requests in that session fail with `PROVIDER_UNAVAILABLE` (the log line, and a gRPC client, say `Selected provider not available`) until the binding expires, about two epochs after it was made. The same happens while the [cache sidecar](../../deployment/cache/index.md) is on v1.8.7 or earlier.

### WebSocket and gRPC subscriptions

Subscriptions fail over differently from requests:

- **Failover within a subscribe, up to the retry limit.** A new subscription tries one upstream, primaries first. If that attempt fails, the router tries the next upstream it has not tried for this subscribe: the other primaries, then the backups. It stops at `--set-relay-retry-limit`, as a request does: the first attempt and at most that many more, so up to four upstreams at the default `3`. On a chain with two primaries and one backup, a failure that every node gives, such as each of them refusing the connection, is tried on all three. When every attempt fails, the subscribe fails, unless it can join a live subscription by then (see below). An upstream whose connection pool in the router has no room for the subscription (an XRP Ledger upstream whose every connection already carries one) is passed without using up a retry: the router turned the subscription away before contacting the node, so the refusal says nothing about the node.
- **Upstreams that would refuse come last within rotation (WebSocket).** Two kinds of upstream would refuse a new WebSocket subscription: an XRP Ledger upstream whose connections all carry a subscription (the router opens at most `--websocket-upstream-connections-per-url` connections to one URL, 10 by default, and each XRP Ledger subscription takes one of its own), and a CometBFT upstream that answered `max_subscription_clients N reached`. That CometBFT upstream is held off for new subscriptions only, with the timing of a [rate-limit hold-off](retry.md#rate-limited-upstreams), until it serves a subscribe again; its requests and its head tracking go on. Among the URLs in rotation, such an upstream comes after every one that would take the subscription, the backups included, so a primary tier with no room sends the subscription to a backup with room. When every URL in rotation would refuse, the subscription still goes to one of them: an XRP Ledger upstream turns it away, and a CometBFT upstream is asked and may take it. After such a refusal the router tries only the other URLs in rotation, not the ones out of rotation.
- **A refusal every node would give ends the subscribe at once.** A node's answer that the request is invalid (invalid params, or a CometBFT subscribe query that does not parse or compile), and a gRPC request the method cannot read (a JSON or binary body the method's input message does not read, or a method that is not server-streaming), are not tried on another upstream. A rate limit is not such a refusal, whatever its code: the next upstream is tried. Up to v1.8.0, a CometBFT query that parses but does not compile is tried on the next upstream.
- **A subscribe that submits a transaction goes to one upstream.** A subscription whose params are a signed transaction (a method the spec marks stateful, such as Substrate's `author_submitAndWatchExtrinsic`) moves to another upstream only when the router could not connect to the first. Once the request may have reached a node, it is not sent to a second one. If the upstream later drops the connection, the subscription is not placed again: it ends with a last notification that says its outcome is unknown, and the client checks the transaction itself.
- **URLs out of rotation last.** A URL the router switched off after errors, or holds out because its latest block stopped moving while the chain went on, is skipped for new subscriptions as it is for requests. A URL that is behind but still moving is not skipped. A WebSocket URL takes no requests, so it is out of rotation when every URL of its upstream that takes requests is. It is used only when no URL in rotation is left, primaries before backups, and there too an upstream that would refuse the subscription comes after one that would not.
- **The same upstream for a WebSocket connection, while it works.** Later subscriptions on the same WebSocket connection go first to the upstream the connection last subscribed on, unless it is out of rotation while a URL in rotation is left, or it would refuse the subscription (see above). An upstream that fails a subscribe loses that place: no answer came back, or the node's answer was its own fault. A rate limit, a `429` on the connection's upgrade included, keeps it.
- **How long an attempt can take.** While another upstream is left to try, one that refuses or closes the connection costs one connection attempt. On gRPC, the last attempt waits for its node up to the connection timeout (30 seconds), so a node that comes back within it still takes the subscription. On WebSocket no attempt waits for its node: a node that refuses the connection fails the attempt at once, the last one included. An upstream that does not answer the connection at all costs up to 30 seconds before the next one is tried, so a gRPC subscribe whose deadline is shorter reaches no other upstream past it. On WebSocket, the connection and the node's answer to the subscribe share one budget, the connection timeout (30 seconds): an upstream that accepts the connection and never answers the subscribe fails the attempt when it runs out. The connection handles nothing else while a subscribe is being placed, unsubscribes included. Up to v1.8.0, an upstream that accepts the WebSocket connection and never answers the subscribe holds the attempt until the connection's liveness check ends it: about 90 seconds if it stops answering pings too, and with no bound while it keeps answering them.
- **Joining a live subscription.** A client whose subscribe matches a live subscription, with the same method and params, joins it rather than opening another, and so does a client whose own attempts all failed, when a live subscription is there by then. When the router would place a new subscription elsewhere first, on a URL in rotation while the live one's URL is out of rotation, or on a primary while the live one is on a backup, it opens a replacement there, and later clients go to the replacement once it is up (next bullet). A URL held off after a rate limit, or held off for new subscriptions (the CometBFT case above), does not count. With nothing in rotation left, clients join a live subscription wherever it is. Up to v1.8.0, clients always join a live subscription, wherever it is: no replacement opens, and a client whose attempts all failed gets the error.
- **A replacement opens in the background.** A client that arrives before the replacement is up joins the old subscription at once and waits for nothing. The clients already on the old subscription stay on it (see below). A subscribe that submits a transaction is never opened again this way, and a replacement goes only to a URL in rotation that is not held off and would not refuse it. After a replacement fails on a URL, no replacement goes to that URL for a while, with the timing of a [rate-limit hold-off](retry.md#rate-limited-upstreams): 30 seconds, doubling each time a replacement fails there again, up to 30 minutes. A subscription that opens on that URL, whatever its method and params, ends the wait and starts the doubling over; on gRPC, a stream counts once its first message arrives. Clients keep joining the old subscription meanwhile, and a failed replacement does not lower the URL's score. A replacement no client joins is closed once the old subscription's clients have all left. A subscription with no live match opens as described above, and the clients that arrive while it opens wait for it. That includes a replacement still opening after the old subscription's clients have all left: if it fails, a client that waited for it does not try that URL again.
- **No move back.** A subscription is never moved to another upstream. One opened on a backup does not move to a primary when the primaries recover. If the upstream drops the connection, the router reconnects to the same upstream; if that fails, the subscription ends and the client has to subscribe again. On WebSocket the router redials with backoff for about 80 seconds before it gives the subscription up, so a node that restarts within that time keeps its subscriptions. An XRP Ledger subscription gets a connection of its own again.
- **A URL that stays out of rotation ends its subscriptions.** When a subscription's URL leaves rotation (switched off after errors, or held out, for example because its latest block stopped moving) and stays out for the head-stall grace, 6 of the chain's block times and at least 30 seconds, while another URL could take the subscription, the router ends the subscription so that its clients subscribe again on a URL in rotation. The grace is how long a URL's head may stand still before the router calls it stalled, so a URL that comes back within it keeps its subscriptions. A WebSocket client's connection is closed with code `1013` and the reason `upstream left rotation, subscribe again`, which ends its other subscriptions on that connection too. A gRPC stream ends with `UNAVAILABLE` and the same message. A subscription that submits a transaction is not sent again: its clients get its last notification, which says its outcome is unknown (`the router stopped watching it after its node left rotation`), and their connections stay open. A subscription on the URL out of rotation is not ended while a connection of one of its clients carries such a subscription, live, on any URL, so that connection is not closed while it does. It ends, for every client on it, once none of their connections carries one, after the transaction's last notification. While the URL stays out, each later end waits twice as long as the one before, up to 30 minutes, so clients that came back to it because no other URL could open their subscription are not ended every few seconds. The wait is the grace again once the URL is back in rotation. With no other URL that could take the subscription, it stays where it is. The router's `subscription_end` log event names this end `left_rotation`, and its `connection_end` event names the close `subscription_left_rotation`. Up to v1.8.0, a subscription stays on its upstream for its whole life, in rotation or not.

### Cross-validation

[Cross-validation](cross-validation.md) draws only on the primaries. When the primaries that can be selected are fewer than the policy needs, the request is refused at once with `insufficient-capacity`. Backups are not added to make up the number. A policy whose `max-participants` equals your number of primaries is therefore refused while any one primary is blocked.

### Cache and read-your-writes

- The [cache](../../deployment/cache/index.md) is checked before any node is picked. A cached answer is served even when every node in both tiers is down (`Router-Provider-Address: Cached`). Answers from a backup are cached exactly like answers from a primary. A request that names, keeps or excludes a node (`router-select-provider`, `router-stickiness`, `router-providers-block`) is never answered from the cache, and the answer to a named or kept node is not written to it.
- **Read-your-writes** (`--read-your-writes-window`, default `30s`): for a short time after a write, a read that names the written transaction or its sender prefers the node that accepted the write, **including a backup**. It is a preference for the first attempt only, and it applies within one router pod.

## Recipes

### A paid provider as backup only

Put your own nodes under `direct-rpc` and the paid provider under `backup-direct-rpc`, as in the example at the top. Normal traffic, including writes, stays on your nodes. Then check:

- **The retry limit.** With four or more primaries, raise `--set-relay-retry-limit` to the number of primaries if an error burst should reach the paid provider at once. Otherwise it is reached only after the primaries are blocked, or by a read's [deciding attempt](#the-deciding-attempt).
- **The window.** Keep `N × --min-relay-timeout` below `--default-processing-timeout`, so quiet primaries leave time for a backup. The Helm chart sets `10s`, so with three or more primaries lower it.
- **Writes.** Leave `--stateful-to-backup` off unless writes should also go to the paid provider while your nodes are up.
- **Archive and debug.** If the paid provider is also your only archive or debug node, those requests go to it on every call. See the next recipe.

### Archive only on the backup

Declare `archive` (and `debug`, `trace`) only on the backup's URL, as in [Methods only a backup serves](#methods-only-a-backup-serves). Do **not** set `archive` on a primary that is pruned. Then:

- Deep-block reads and `router-extension: archive` requests go to the backup, and nothing else does while your primaries are healthy.
- Send `router-extension: archive` for by-hash methods and EIP-1898 `{"blockHash": …}` block objects.
- Run `smartrouter health <config> --include-backup` after a deploy, and confirm the backup passed its `archive` check.

## Observability

| Signal | What it tells you |
|---|---|
| `Router-Provider-Address` on a reply | the node that answered. Compare it with your backup names |
| `rpc_endpoint_total_relays_serviced{endpoint_id="<backup name>"}` | requests each backup served |
| `smartrouter_csm_blocked_providers` | how many primaries are blocked. When it reaches your primary count, the backups carry the traffic |
| `smartrouter_endpoint_serving_tier` | `2` primaries registered, `1` only backups registered, `0` none. It follows registration at startup, at each full verification pass and at each verification retry, **not** runtime failover: it stays `2` while blocked primaries leave all traffic to the backups |
| `smartrouter_provider_verification_failed{tier="backup"}` | which backup is failing which check right now, and what it lost: an add-on (`scope="service"`), a node url (`scope="url"`) or the whole backup (`scope="provider"`). See [Spec verification failures](../../reference/metrics.md#spec-verification-failures) |
| `smartrouter health <config> --include-backup` | whether each backup URL and add-on passes its checks |

See the [Metrics reference](../../reference/metrics.md) for labels.
