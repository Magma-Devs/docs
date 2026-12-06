---
title: "Config file"
description: "Reference for the Smart Router YAML config file: projects, upstreams, selection, and failover."
---

# The config file

A Smart Router config is a single YAML file that lists the **listeners** the router
opens (`endpoints`) and the **upstreams** it routes to (`direct-rpc`). Use this page to
look up a key in that file.

Both lists are required. A few other top-level keys are optional. You tune everything
else (node selection, failover, timeouts) with [CLI flags](../reference/cli.md), not
the file.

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
| `resp-cache` | no | Block that configures a [Redis / Valkey cache backend](../deployment/cache/redis.md) instead of the sidecar. When both are set, it takes precedence over `cache-be`. See [`resp-cache`](#resp-cache-redis-valkey-cache). |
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
| `api-interface` | yes | `jsonrpc`, `rest`, `grpc`, `tendermintrpc`, or `graphql`. The chain spec must support it. A `graphql` listener accepts HTTP `POST` only (any path; other methods get `405`) and serves no subscriptions. |
| `tls-enabled` | no | Serve this listener over TLS using a self-signed certificate. Default `false`. |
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
| `group-label` | no | Optional provider-group id (e.g. `quicknode`, `alchemy`, `infura`, or a tier such as `tier-1`) for [cross-validation](failover/cross-validation.md) group-diversity policies. Has no effect unless a policy requires group spread. |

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
| `url` | Connection URL. Schemes: `http(s)://`, `ws(s)://`, `grpc(s)://`. A `jsonrpc` backend on an ETH1-derived spec needs a paired `wss://` url. A `graphql` backend's url is the full GraphQL endpoint, path included (e.g. `https://graphql.mainnet.sui.io/graphql`): the router POSTs to it as-is. |
| `timeout` | Per-URL request timeout, e.g. `10s`. Defaults to the spec value. |
| `addons` | Add-ons and extensions this URL serves, e.g. `["archive", "debug"]`. A request for an add-on goes only to URLs that list it. The URL still takes ordinary requests unless `standalone-addons` is set. |
| `standalone-addons` | `true` makes this URL serve only the add-ons in `addons`, and no ordinary traffic. Default `false`. See [A URL that serves only its add-ons](#standalone-addons-a-url-that-serves-only-its-add-ons). |
| `methods` | Restrict this URL to a specific method list. When set, only those methods route here. |
| `internal-path` | Path override when proxying through a gateway. |
| `ip-forwarding` | Forward the client IP via `X-Forwarded-For` to the upstream. |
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

### `grpc-config` - gRPC descriptors

These settings apply only to `grpc` interfaces.

| Field | Default | Description |
| --- | --- | --- |
| `descriptor-source` | `reflection` | `reflection` (server reflection), `file` (a compiled descriptor set), or `hybrid` (reflection, then file). |
| `descriptor-set-path` | - | Path to a protobuf `FileDescriptorSet`. Required for `file` / `hybrid`. |
| `reflection-timeout` | `5s` | Timeout for reflection queries. |
| `allow-insecure` | `false` | Allow non-TLS `grpc://`. For dev/test only. |

## `resp-cache` - Redis / Valkey cache

This optional block points the router's cache at a RESP-compatible store (Redis, Valkey, or
a managed service such as ElastiCache) instead of the `cache-be` sidecar. When both are
set, the store serves. The [Redis / Valkey backend](../deployment/cache/redis.md) page
explains the topologies, credential rotation, the read/write split and how the router
behaves when the store fails.

```yaml
resp-cache:
  topology: sentinel
  addresses: ["sentinel-1:26379", "sentinel-2:26379", "sentinel-3:26379"]
  master-name: "mymaster"
  key-prefix: "eth-mainnet"
  password-file: /etc/smartrouter/resp-cache.pw
  sentinel-password-file: /etc/smartrouter/resp-sentinel.pw
  pool-size: 20
  expiration:
    finalized-multiplier: 1.5
```

| Key | Default | Description |
| --- | --- | --- |
| `topology` | `standalone` | `standalone`, `sentinel` or `cluster`. |
| `addresses` | - (required) | Standalone: the store's address, exactly one. Sentinel: the **Sentinel** addresses. Cluster: the configuration endpoint, which the router uses to discover the nodes. `--resp-cache-addresses` overrides it. |
| `read-addresses` | *(unset)* | Separate endpoint(s) for reads. Writes stay on `addresses`. See [Multi-region reads](../deployment/cache/redis.md#multi-region-reads-readwrite-split). |
| `master-name` | - | The name the Sentinels monitor the primary under. Required with `topology: sentinel`, and refused with any other topology. |
| `username` / `password` | *(unset)* | Static credentials for the store. |
| `password-file` | *(unset)* | A file that holds the password, or `username:password`. Under `standalone` and `cluster`, the router reads it every `credential-refresh-interval` and re-authenticates live connections when it changes. Under `sentinel`, it reads the file for each new connection. Cannot be used together with `password`. The first `:` separates a username, so the password cannot contain one. |
| `credential-refresh-interval` | `10s` | How often the router reads `password-file` under `standalone` and `cluster`. |
| `sentinel-username` / `sentinel-password` / `sentinel-password-file` | *(unset)* | The Sentinels' own credentials, separate from the store's. Valid only with `topology: sentinel`. Read once, at start: a changed file applies when the router restarts. |
| `db` | `0` | Logical database. Not valid with `topology: cluster`. |
| `key-prefix` | `sr` | The keyspace this router takes in the store: letters, digits, `.`, `_` and `-`. Routers on one prefix serve each other's cached answers and share one chain tip, so give two routers one prefix only when they read the same nodes. `--resp-cache-key-prefix` overrides it. |
| `tls.enabled` | `false` | TLS to the store. It must be `true` whenever another `tls.*` key is set. |
| `tls.ca-file`, `tls.cert-file`, `tls.key-file`, `tls.server-name`, `tls.insecure-skip-verify` | *(unset)* | The CA bundle, the client keypair for mTLS, the verification name, and skipping verification (testing only). See the [configuration reference](../deployment/cache/redis.md#configuration-reference). |
| `dial-timeout` | `500ms` | Limit on opening a connection, TLS handshake included. |
| `read-timeout` / `write-timeout` | client defaults | Per-operation network limits. |
| `pool-size` | client default (10 × `GOMAXPROCS`) | Connections the router keeps open to the store. A `read-addresses` client has a pool of its own. |
| `expiration.finalized` | `1h` | Lifetime of a finalised answer. |
| `expiration.finalized-multiplier` | `1` | Multiplier on `expiration.finalized`. `1.5` keeps a finalised answer for 90 minutes. |
| `expiration.non-finalized` | `500ms` | Floor of a recent ("latest") answer's lifetime. The lifetime is an eighth of the chain's block time, and never shorter than this floor. |
| `expiration.non-finalized-multiplier` | `1` | Multiplier on `expiration.non-finalized`. |
| `expiration.node-errors` | `250ms` | Lifetime of a cached node error on a finalised block. |
| `expiration.blocks-hashes-to-heights` | `48h` | Lifetime of a block-hash→height mapping. The router writes no such mappings, so this setting has no effect. |

The router refuses to start on a key the block does not define, on any `resp-cache` key
set without `addresses`, and on a combination the table rules out. Every `expiration`
duration needs a unit (`1h`, `3600s`, `250ms`). Values are read literally: a `${VAR}` in
this block is not expanded.

The `expiration` keys set the same lifetimes as the sidecar's `--expiration*` flags, but a
router does not read the sidecar's flags. To keep a sidecar's tuning on a store, set the
same values here.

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

## Secrets

Never commit API keys. Put them in upstream URLs or `auth-config` as `${VAR}`
placeholders, and render them at run time. See [Authentication](authentication.md).
The rendered URL contains the full key and is a bearer credential, so generated
configs go to the gitignored `config/local/` by default.

## See also

- [Authentication](authentication.md) - `auth-config`, `${VAR}` secrets, mTLS.
- [CLI reference](../reference/cli.md) - every runtime flag.
- [Supported chains](../reference/chains/index.md) - valid `chain-id` / `api-interface` values.
