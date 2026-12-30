---
title: "Config file"
description: "Reference for the Smart Router YAML config file: listeners, upstream nodes, backups, cache, and cross-validation policies."
---

# The config file

A Smart Router config is a single YAML file that lists the **listeners** the router
opens (`endpoints`) and the **upstreams** it routes to (`direct-rpc`). Use this page to
look up a key in that file.

Both lists are required. A few other top-level keys are optional. Tune selection and failover with [CLI flags](../reference/cli.md). Flags read through Viper, such as `qos-*`, `bench-after` and `stateful-to-backup`, can also be top-level YAML keys. Flags bound directly to Go variables, including `strategy` and `set-relay-retry-limit`, must be passed on the command line.

Pass the file to the router as a positional argument:

```bash
smartrouter path/to/config.yml --use-static-spec specs/
```

Working examples live under
[`config/smartrouter_examples/`](https://github.com/Magma-Devs/smart-router/tree/main/config/smartrouter_examples).
The fastest way to a real config is to copy one and edit it, or to let the
[wizard](../deployment/wizard.md) generate one.

## A minimal config

```yaml
metrics-listen-address: "0.0.0.0:7779"

endpoints:
  - network-address: "0.0.0.0:3360"
    chain-id: "ETH1"
    api-interface: "jsonrpc"

direct-rpc:
  - name: "eth-publicnode"
    chain-id: "ETH1"
    api-interface: "jsonrpc"
    node-urls:
      - url: "https://ethereum-rpc.publicnode.com"
      - url: "wss://ethereum-rpc.publicnode.com"
```

The router pairs each `endpoints[]` listener with the `direct-rpc[]` nodes that
share its `chain-id` + `api-interface`. A listener with no matching node does not
serve. A node with no matching listener is never used.

## Top-level keys

| Key | Required | What it is |
| --- | --- | --- |
| `endpoints` | yes | The listeners the router opens, one per chain × API interface. |
| `direct-rpc` | yes | The upstream node pool. |
| `backup-direct-rpc` | no | Emergency-fallback nodes. The router uses them only for a request that no primary can take. Same shape as `direct-rpc`. Names must not repeat a `direct-rpc` name. See [Primary and backup nodes](failover/backup.md). |
| `cache-be` | no | Address of the [cache](../deployment/cache/index.md) sidecar, e.g. `cache:20100`. Omit it to disable caching. |
| `resp-cache` | no | Block that configures a [Redis / Valkey cache backend](../deployment/cache/redis.md) instead of the sidecar. When both are set, it takes precedence over `cache-be`. |
| `secondary-cache-be` | no | Address of an optional read-only [secondary cache](../deployment/cache/secondary.md). The router checks it when the primary cache misses. `secondary-cache-timeout` and `secondary-cache-mode` tune it. |
| `metrics-listen-address` | no | Prometheus `/metrics` address, e.g. `0.0.0.0:7779`. `disabled` turns metrics off. `--metrics-listen-address` overrides it. |
| `cross-validation` | no | Per-method operator policies for [cross-validation](#cross-validation) (mandate, cap, or forbid). |

!!! warning "Deprecated keys removed"
    The old `static-providers` / `backup-providers` keys have been removed. Use
    `direct-rpc` / `backup-direct-rpc`.

## `endpoints[]` - listeners

Each entry opens one listening socket for one chain + interface.

| Field | Required | Description |
| --- | --- | --- |
| `network-address` | yes | `host:port` to listen on, e.g. `0.0.0.0:3360`. |
| `chain-id` | yes | Spec chain id (`ETH1`, `SOLANA`, `COSMOSHUB`, …). Must resolve from `--use-static-spec`. |
| `api-interface` | yes | `jsonrpc`, `rest`, `grpc`, `tendermintrpc`, or `graphql`. The chain spec must support it. A `graphql` listener accepts HTTP `POST` only (any path; other methods get `405`) and serves no subscriptions; see [GraphQL interface](../interfaces/graphql.md). |
| `tls-enabled` | no | For gRPC listeners only, serve TLS using a self-signed certificate. Default `false`. |
| `health-check-path` | no | HTTP path that returns `200` for liveness probes. Default `/router/health`, from v1.7.0. |

```yaml
endpoints:
  - network-address: "0.0.0.0:3360"
    chain-id: "COSMOSHUB"
    api-interface: "rest"
  - network-address: "0.0.0.0:3361"
    chain-id: "COSMOSHUB"
    api-interface: "grpc"
```

## `direct-rpc[]` - upstream nodes

Each entry is one named backend that serves one chain + interface, with one or more URLs.

| Field | Required | Description |
| --- | --- | --- |
| `name` | yes | Human-readable label. It shows up in logs and as the Prometheus `endpoint_id`. |
| `chain-id` | yes | Chain this backend serves. Must match an `endpoints[]` entry. |
| `api-interface` | yes | Interface this backend serves. Must match the listener. |
| `node-urls` | yes | One or more URL entries (below). |
| `stake` | no | Optional weight for selection scoring. Omit it (or set `0`) to apply the default static-node boost. |
| `group-label` | no | Optional provider-group id (e.g. `quicknode`, `alchemy`, `infura`, or a tier such as `tier-1`) for [cross-validation](failover/cross-validation.md). It has no effect on its own. A policy uses it to require [group spread](failover/cross-validation.md#group-diversity), and a client uses it to [ask only some groups](failover/cross-validation.md#ask-only-some-groups). |

```yaml
direct-rpc:
  - name: "eth-publicnode"
    chain-id: "ETH1"
    api-interface: "jsonrpc"
    node-urls:
      - url: "https://ethereum-rpc.publicnode.com"
      - url: "wss://ethereum-rpc.publicnode.com"
```

A node that serves add-ons lists them on its `http(s)://` URL. Its `wss://` URL takes only subscriptions and needs no `addons` (the one exception is under [How `addons` apply](#how-addons-apply)):

```yaml
direct-rpc:
  - name: "eth-own-node"
    chain-id: "ETH1"
    api-interface: "jsonrpc"
    node-urls:
      - url: "https://eth-node.example.com"
        addons: ["debug", "archive"]  # debug_* methods and old blocks, plus everything else
      - url: "wss://eth-node.example.com"  # subscriptions only, so no addons
```

### `node-urls[]` - per-URL options

| Field | Description |
| --- | --- |
| `url` | Connection URL. Schemes: `http(s)://`, `ws(s)://`, `grpc(s)://`. On a chain with subscriptions, such as ETH1 `jsonrpc`, pair each `http(s)://` url with a `ws(s)://` one: an upstream without one serves everything else over http and publishes [`missing-url`](../reference/metrics.md#the-websocket-as-its-own-part). A `graphql` backend's url is the full GraphQL endpoint, path included (e.g. `https://graphql.mainnet.sui.io/graphql`): the router POSTs to it as-is. |
| `timeout` | Extra time added to the attempt budget, e.g. `10s`. Defaults to `0`; not a separate per-URL deadline. |
| `addons` | Add-ons and extensions this URL serves, e.g. `["archive", "debug"]`. A request for an add-on goes only to URLs that list it. The URL still takes ordinary requests unless `standalone-addons` is set. |
| `standalone-addons` | `true` makes this URL serve only the add-ons in `addons`, and no ordinary traffic. Default `false`. See [A URL that serves only its add-ons](#standalone-addons-a-url-that-serves-only-its-add-ons). |
| `methods` | Restrict this URL to the listed methods. Only those methods route here, and each of them goes to the URLs that list it while one of them is in rotation. See [Restricting a URL to some methods](#methods-restricting-a-url-to-some-methods). |
| `internal-path` | The path of the chain's spec this URL serves, such as `/v2`, on a chain whose spec serves APIs under paths of its own. See [The URL for each path of the spec](#internal-path-the-url-for-each-path-of-the-spec). |
| `ip-forwarding` | Forward the client IP via `X-Forwarded-For` to the upstream. No effect on gRPC. |
| `skip-verifications` | Skip chain-tracker startup checks for this URL, e.g. `["pruning", "tx-indexing"]`. |
| `auth-config` | Per-URL authentication. See [Authentication](authentication.md). |
| `grpc-config` | gRPC descriptor settings (below). |
| `accept-encoding` | `identity` (default) or `gzip`. `gzip` asks this upstream to compress its replies. See [Compressed upstream replies](#accept-encoding-compressed-upstream-replies). |

```yaml
    node-urls:
      - url: "https://your-eth-provider.example.com"
        timeout: 10s
        addons: ["bundler", "debug"]
        auth-config:
          auth-headers:
            x-api-key: "${RPC_KEY_ETH}"
      - url: "wss://your-eth-provider.example.com/websocket"
```

#### How `addons` apply

Each URL's `addons` cover that URL only. A request for an add-on method, or a read of a block old enough to need `archive`, goes to an `http(s)://` URL that lists it. [Methods only a backup serves](failover/backup.md#methods-only-a-backup-serves) explains what happens when no URL does. A `ws(s)://` URL carries only subscriptions, and the router can send a subscription to any `ws(s)://` URL of the chain and interface whatever its `addons`, so it needs none. The exception is a node that serves only an add-on, set with [`standalone-addons`](#standalone-addons-a-url-that-serves-only-its-add-ons) (for example an EVM node for Acala's `evm` add-on): give its `ws(s)://` URL the same `addons` and `standalone-addons: true`. Otherwise the router checks that URL against the base collection, which the node does not serve, and refuses it.

Those two fields get the URL admitted. They do not keep other subscriptions off it, because subscription routing ignores `standalone-addons` as it ignores `addons`: on Acala, a Substrate subscription such as `chain_subscribeNewHeads` can be sent to the EVM node's `wss://` URL, and an `eth_subscribe` to the Substrate node's. An add-on's own subscriptions, such as `debug_subscribe` on ETC, can likewise go to any `ws(s)://` URL of the chain and interface. A node that answers that it has no such method costs that subscribe one attempt, and the router tries the next `ws(s)://` URL, up to [`--set-relay-retry-limit`](../reference/cli.md#retry-timeout-failover) more times. A subscribe fails only when each attempt it gets lands on a node without the method.

!!! warning "Routers before v1.6.5"
    Before v1.6.5, a URL that listed an extension such as `archive`, alone or with an add-on as in `["debug", "archive"]`, could take its whole `direct-rpc` entry out at startup, with `not all requirements supported in chainRouter` or `no chain proxy supporting requested extensions`. `smartrouter health` reported the first as `create chain router: …`. From v1.6.5 each URL is checked on its own, and the config works as written.

### `standalone-addons` - a URL that serves only its add-ons

A URL with `addons` takes two kinds of requests: requests for those add-ons, and
ordinary requests for the chain's normal API. Set `standalone-addons: true` when the
URL can answer only the add-on methods. The router then sends it requests for its
add-ons and nothing else.

Use it when the add-on is a separate service and not a full node with extra methods.
Examples are an EVM endpoint beside a Substrate node, a `debug` node you keep away
from ordinary traffic, or a transaction-submit service your spec defines as an add-on.

```yaml
    node-urls:
      - url: "https://node.example.com"
      - url: "https://debug.example.com"
        addons: ["debug"]
        standalone-addons: true
```

- The router reads the block height of such a URL from its add-ons' own methods,
  never from the chain's normal API, which the URL may not serve.
- Ignored, with a warning at startup, when `addons` lists no add-on: empty, or only
  extensions such as `archive`.
- On a `ws(s)://` URL it decides which checks the URL must pass, not which
  subscriptions it gets. See [How `addons` apply](#how-addons-apply).

### `methods` - restricting a URL to some methods

```yaml
    node-urls:
      - url: "https://eth-node.example.com"
      - url: "https://eth-node.example.com:8645"  # the same node's second RPC port, kept for calls
        methods: ["eth_call", "eth_estimateGas"]
```

The URLs of one provider entry are one node, and the router reads them that way (see [Verification and head reads follow the list](#verification-and-head-reads-follow-the-list)). A URL that reaches another node, such as a separate node kept for calls, goes in an entry of its own.

Routers before v1.7.2 send every method to any URL of the provider, whatever its list.

Within one provider, the router routes by method like this:

- A URL with a `methods` list takes only the methods it names.
- A method that a URL names goes only to the URLs that name it and serve the request's `internal-path`, add-on and extensions (such as `archive`).
- Every other method goes to the provider's URLs that have no list, other than its `ws(s)://` URLs.
- While every URL that names a method is out of rotation (switched off after failures, or its latest block has stopped moving while the chain moves on), the method goes to a URL with no list, so the provider still answers it. A URL held off after a rate limit (`429`) keeps its methods.
- A provider whose every URL on a path, other than its `ws(s)://` URLs, has a list gets no other method on that path, even with a `wss://` URL beside them, which carries only subscriptions. The router logs this when it loads the provider.

Name each method as the chain spec names it. A method the spec does not define never matches a list. A JSON-RPC batch of two or more requests goes to a URL with no list.

Across providers:

- A provider with no URL for a request's method is not offered that request, as a provider without the request's add-on is not.
- A [sticky session](sticky-sessions.md#a-method-the-sessions-node-has-no-url-for) whose provider has no URL for a request's method keeps its provider. That request is served by a provider with a URL for the method, picked for that request alone. This holds with and without `--shared-state`. Routers up to v1.7.6 [do otherwise](sticky-sessions.md#a-method-the-sessions-node-has-no-url-for).
- `router-select-provider` naming a provider with no URL for the method is refused. With [`router-select-provider-allow-retry: true`](../api/directives.md#pin-to-a-specific-node), the request goes to the rest of the pool. Routers up to v1.7.6 refuse it even with that header.

#### Verification and head reads follow the list

The router verifies each URL when it loads a provider, and again at each full verification pass ([`--verifications-interval`](../reference/cli.md#lifecycle-health)), with its chain's checks: on Ethereum, `eth_chainId`, `eth_getCode` and `eth_getBlockByNumber`, some of them measured from the head it reads with `eth_blockNumber`. A URL is not sent a check whose method its list leaves out when another URL of its entry runs the same check, on the same path and connection type. It takes that URL's result from the same pass:

- A pass admits it. A wrong value, such as a block the node has pruned, refuses it with the other URL.
- A node that does not know the method costs it nothing: its list already keeps that method off it.
- A result that says nothing about the node is not taken: the other URL could not be reached, timed out, or answered with an HTTP error such as a gateway's `503`. Nor is any result from a URL that failed its own chain check. The URL is then asked the check itself.

Every URL is asked its own chain check (such as `eth_chainId` on Ethereum, `getblockhash` for a fixed block on Bitcoin, or `status` on CometBFT chains), whatever its list, and a URL on another chain is refused. A URL whose node does not know the chain check's method passes only when another URL of its entry passed that check in the same pass. Otherwise it is refused, because its chain cannot be verified.

When the router asks a URL a check its list leaves out:

- **The node does not know the method** (JSON-RPC `-32601`, gRPC `UNIMPLEMENTED`, HTTP `501`): the URL stays in rotation for its listed methods, and the check is reported as a warning, not a failure. The chain check is the exception above.
- **A wrong value**, or a `401` or `403`, refuses the URL.
- **A rate limit** (`429`) neither refuses nor holds the URL. The check is asked again later.
- **An answer that decides nothing** (a timeout, any other HTTP error status, an error reply that is not method-unknown): when the router loads the provider, it holds the URL out of rotation, with [`rpc_endpoint_url_out_of_rotation`](../reference/metrics.md) `reason="verification-inconclusive"`. The URL is lent only as a route's last URL, and its replies are never cached. At a later pass the URL keeps the state it had: in rotation, held or refused. Either way the check is asked again on the verification backoff.

A URL whose list leaves out the head method (`eth_blockNumber` on Ethereum) is not polled for its head while another URL of its entry reads it. The provider's head comes from that URL, and the URL shows `rpc_endpoint_url_block_tracking` `0` and has no `rpc_endpoint_url_latest_block` series. When every URL of the entry leaves the head method out, the first of them in the config is polled for the rest.

Up to v1.8.0, every check and every head read goes to every URL, whatever its list: a URL whose node answers only its listed methods fails verification and is dropped.

Subscriptions read the list too, by the same rules among the provider's URLs that carry subscriptions (its `ws(s)://` URLs, or every URL of a gRPC provider). A `ws(s)://` URL whose list does not name the subscribe method (`eth_subscribe`, or the chain's other subscription methods) never receives that subscription. While a `ws(s)://` URL that names it is in rotation, the provider's `ws(s)://` URLs with no list do not receive it either. On gRPC, a streaming method goes only to URLs that may take it by the same rules. Routers up to v1.8.0 do otherwise: a `ws(s)://` or gRPC URL with a list still receives every subscription.

### `internal-path` - the URL for each path of the spec

Some chain specs serve APIs under paths of their own, such as `/rpc/v0_8` on Starknet, or `/v2`
and `/v3` on TON. A request for one of those APIs goes to a URL that serves its path.

- A URL with `internal-path` serves that path, and the router dials it as written.
- A URL without `internal-path` serves the spec's root APIs, if the spec has any, and the spec's
  paths: an `http(s)://` URL the paths without subscriptions, a `ws(s)://` URL the paths with
  them. For each path, the router dials the URL with the path put under the URL's own path, one
  slash between them, and the URL's query after it: `https://node.example/key?network=main`
  serves `/v2` at `https://node.example/key/v2?network=main`. A URL whose own path already ends
  in a spec path is the exception, in the next two items.
- A URL without `internal-path` whose own path already ends in a spec path serves that path as
  written, a query or one trailing slash after the path included:
  `https://node.example/api/v2?api_key=KEY` and `https://node.example/api/v2/` serve `/v2` as
  written. A query that only spells the path does not count:
  `https://node.example/api?next=/v2` serves `/v2` at `https://node.example/api/v2?next=/v2`.
- Such a URL serves each of the spec's other paths in that path's place, not under it. The
  router cuts the path, and one trailing slash after it, off the end of the URL's own path, puts
  the other path there, and keeps the URL's query. On TON,
  `https://toncenter.com/api/v2?api_key=KEY` serves `/v2` as written and `/v3` at
  `https://toncenter.com/api/v3?api_key=KEY`, and `https://node.example/api/v2/` serves `/v3` at
  `https://node.example/api/v3`. When the URL's own path ends in more than one spec path, the
  longest is the one replaced: on Starknet, `wss://node.example/ws/rpc/v0_8` ends in both
  `/ws/rpc/v0_8` and `/rpc/v0_8`, and serves `/ws/rpc/v0_9` at `wss://node.example/ws/rpc/v0_9`.

The router does not ask whether a node serves the other paths at those URLs. A URL its node does
not serve fails that path's checks at startup, as any URL does, and serves none of that path's
requests. When a node serves its paths at URLs of another shape, set `internal-path` on each
URL:

```yaml
    node-urls:
      - url: "https://node.example/api/v2?api_key=${RPC_KEY}"
        internal-path: "/v2"
      - url: "https://node.example/api/v3?api_key=${RPC_KEY}"
        internal-path: "/v3"
```

Up to v1.8.0, the router appends the path to the URL's text, unless that text already ends in
the path: `https://node.example/key?network=main` serves `/v2` at
`https://node.example/key?network=main/v2`, `https://node.example/api/v2/` serves it at
`https://node.example/api/v2//v2`, and `https://node.example/api?next=/v2` serves it as written.
A URL whose text ends in another spec path gets the path appended too:
`https://node.example/api/v2` serves `/v3` at `https://node.example/api/v2/v3`.

### `accept-encoding` - compressed upstream replies

By default the router asks every upstream for uncompressed replies
(`Accept-Encoding: identity`). Set `accept-encoding: gzip` on a URL to ask that
upstream for gzip instead. The router decompresses each reply before it validates,
caches or returns it, so clients get the same response either way. A separate flag,
[`--response-compression`](../reference/cli.md#cors-http), sets what clients receive.

With gzip, the router spends more CPU and reads fewer bytes. Decompressing costs CPU
on every reply, which is why gzip is off by default. It helps when replies are large
and reading them is the bottleneck. For example, a Solana `getBlock` reply is several
megabytes of JSON, and gzip makes it four to six times smaller, so the router reads
that much less through TLS and HTTP/2. Measure it against your upstream before you
rely on it. The saving depends on how well that upstream's replies compress, and an
upstream may not compress at all.

```yaml
    node-urls:
      - url: "https://solana-mainnet.gateway.tatum.io"
        accept-encoding: gzip
        auth-config:
          auth-headers:
            x-api-key: "${RPC_KEY_SOLANA}"
```

- Values are `identity` and `gzip`, and case does not matter. Any other value stops
  the router at startup.
- Only `http(s)://` URLs use it. `ws(s)://` and `grpc(s)://` URLs ignore it.
- An upstream that answers uncompressed anyway is read as it is.
- An answer under any status but a `2xx` that an upstream sends in another coding anyway
  (`deflate`, `br`, `zstd`, or several) is decoded before the router reads it. See
  [Upstream response headers](../api/directives.md#upstream-response-headers).
- A gzip reply that inflates past 128 MiB, or past 1 MiB under a status of `400` or more, is
  not served, and the router asks another node. A `429` past the limit goes back without its
  body when no other node answers. Up to v1.8.4 a reply under a status below `400` had no limit, and up to v1.8.1 no gzip reply had one.

### `grpc-config` - gRPC descriptors

These settings apply only to `grpc` interfaces. See [gRPC](../interfaces/grpc.md#reflection-and-descriptors)
for what the router uses descriptors for.

| Field | Default | Description |
| --- | --- | --- |
| `descriptor-source` | `reflection` | `reflection` (server reflection), `file` (a compiled descriptor set), or `hybrid` (the descriptor set first, then reflection for anything the set lacks). |
| `descriptor-set-path` | - | Path to a binary protobuf `FileDescriptorSet`. It is read once, so a change needs a restart. Required for `file`. With `hybrid` and no path, only reflection is used. |
| `reflection-timeout` | `5s` | Timeout for one descriptor lookup. Must be between `100ms` and `30s`. |
| `allow-insecure` | `false` | Allow a `grpc://` URL. A `grpc://` URL needs it even with `auth-config.use-tls`. For dev/test only. |

## Cross-validation

This optional top-level block sets per-method operator policies for
[cross-validation](failover/cross-validation.md). A policy can **mandate** it (with
floors/caps that clients cannot weaken), or **forbid** clients from requesting it.
Without this block, only clients turn cross-validation on, through the
[request headers](../api/directives.md#request-cross-validation).

```yaml
cross-validation:
  policies:
    # Mandate consensus for a sensitive read, capped so clients can't fan out wider.
    - chain-id: "ETH1"
      api-interface: "jsonrpc"
      method: "eth_getLogs"
      enabled: true
      agreement-threshold: { floor: 2 }
      max-participants: { floor: 3, cap: 5 }
    # Forbid clients from cross-validating a non-deterministic method.
    - chain-id: "ETH1"
      api-interface: "jsonrpc"
      method: "eth_blockNumber"
      forbid-caller-cv: true
```

| Field | Description |
| --- | --- |
| `chain-id` / `api-interface` / `method` | Which requests the policy applies to (method casing is preserved). |
| `enabled` | Mandate cross-validation for this method. |
| `max-participants` / `agreement-threshold` / `min-groups` | Bounds. Each takes `{ floor, cap }`. A client header can raise the value up to the cap, but cannot go below the floor. |
| `per-group-quorum` | Require each of `min-groups` groups to reach the threshold on its own (needs `min-groups > 1`). |
| `forbid-caller-cv` | Disable cross-validation for this method, even if a client sends the headers. Cannot be combined with `enabled`. |

!!! warning "Node URL `methods` lists narrow the providers a policy counts"
    A request is cross-validated among the providers that can take its method on its add-on and
    extensions. A provider whose node URLs' [`methods`](#methods-restricting-a-url-to-some-methods)
    lists leave the method out is not one of them. A `max-participants` floor above the providers
    left, or a `min-groups` above the groups they span, is refused with `insufficient-capacity` or
    `insufficient-groups` before any node is asked. In the example above, `eth_getLogs` needs three
    providers with a URL for it. Up to v1.7.6, a `max-participants` floor above them was not
    refused: the providers left answered when they reached `agreement-threshold`. The startup log
    warns about a policy that cannot be met. It checks the base collection and each add-on and each
    extension alone, so a request that carries an add-on together with an extension can still be
    refused with no warning. Up to v1.7.6, it checks the base collection only and ignores `methods`
    lists, so a policy left short only by `methods` lists, or only on an add-on or extension, gets
    no warning.

## Secrets

Never commit API keys. Put them in upstream URLs or `auth-config` as `${VAR}`
placeholders, and render them at run time. See [Authentication](authentication.md).
The rendered URL contains the full key and is a bearer credential, so generated
configs go to the gitignored `config/local/` by default.

## See also

- [Authentication](authentication.md) - `auth-config`, `${VAR}` secrets, mTLS.
- [CLI reference](../reference/cli.md) - every runtime flag.
- [Supported chains](../reference/chains/index.md) - valid `chain-id` / `api-interface` values.
