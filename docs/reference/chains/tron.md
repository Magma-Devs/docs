---
title: "TRON"
description: "Serve TRON with Smart Router: the JSON-RPC and HTTP APIs, and how the solidity add-on routes confirmed-state reads."
---

# TRON

Smart Router serves TRON mainnet over JSON-RPC and over java-tron's HTTP API. The HTTP API is two APIs: `/wallet/…` and `/walletsolidity/…`. They answer different questions, and an upstream URL does not always serve both. This page covers which is which and how to configure the URLs so each request reaches one that serves it.

## Endpoint

| | |
|---|---|
| `chain-id` | `TRX` (testnets: `TRXT`, `TRXN`) |
| Interfaces | [`jsonrpc`](../../interfaces/jsonrpc.md), [`rest`](../../interfaces/rest.md) |
| Spec | [`tron.json`](https://github.com/Magma-Devs/lava-specs/blob/main/tron.json) in the lava-specs catalog |

## Three surfaces

| Surface | Interface | What it serves |
|---|---|---|
| JSON-RPC | `jsonrpc` | java-tron's Ethereum-style JSON-RPC (`eth_blockNumber`, `eth_call`, `eth_getBlockByNumber`, …) |
| `/wallet/…` | `rest` | The full node's HTTP API: the **latest** state, possibly not yet confirmed, and every write (`createtransaction`, `broadcasttransaction`, `triggersmartcontract`, …) |
| `/walletsolidity/…` | `rest`, add-on `solidity` | The solidity node's HTTP API: **confirmed**, irreversible state only, read-only. The same method names as `/wallet/…` (`getnowblock`, `getaccount`, `gettransactioninfobyid`, …) |

`/wallet/getaccount` and `/walletsolidity/getaccount` take the same request and can return different answers: the second leaves out anything not yet confirmed. Check a balance or a payment on `/walletsolidity/…`. A transaction read from `/wallet/…` can later be rolled back.

A java-tron node serves the two HTTP APIs on separate ports (8090 for `/wallet/…`, 8091 for `/walletsolidity/…`). A provider fronts them as it chooses: one URL for both, or one URL for each, sometimes with separate credentials.

## How requests are routed

The `/walletsolidity/…` methods are the spec's `solidity` add-on. So:

- A `/wallet/…` request goes to any `rest` URL of the chain that serves the base collection.
- A `/walletsolidity/…` request goes only to a URL whose `addons` include `solidity`. A URL without it is never asked. That matters, because a full-node URL typically answers `/walletsolidity/…` with an HTML `405` page.
- When no primary URL declares `solidity`, a backup that declares it serves the request. See [Backup tier](../../configuration/failover/backup.md).
- When no URL in either tier declares `solidity`, the request fails with `503` and the router's `NO_PROVIDERS` error, and no upstream is contacted. Routers up to v1.8.0 answer `500` and `No Providers For Addon`.

At startup the router runs the spec's `solidity` check on every URL that declares the add-on. A URL that fails it does not serve the add-on.

## Configure the URLs

Tag a `rest` URL with the `solidity` add-on when it serves both HTTP APIs.

| The URL serves | Set |
|---|---|
| `/wallet/…` only | nothing |
| `/wallet/…` and `/walletsolidity/…` | `addons: ["solidity"]` |

A URL tagged with an add-on still serves the base collection too. So a URL that serves `/walletsolidity/…` and not `/wallet/…` is not one to tag. At startup it is asked the base checks, which are `/wallet/…` requests, and it fails them; ordinary `/wallet/…` traffic would also be sent to it. When a provider gives you one URL per API, ask it for one URL that serves both, or leave its solidity URL out and serve `/walletsolidity/…` from a provider whose URL does.

```yaml
endpoints:
  - network-address: "0.0.0.0:3360"
    chain-id: "TRX"
    api-interface: "rest"

direct-rpc:
  # A provider whose URL serves /wallet only
  - name: "provider-a"
    chain-id: "TRX"
    api-interface: "rest"
    node-urls:
      - url: "https://tron-fullnode.provider-a.example/${PROVIDER_A_KEY}"

backup-direct-rpc:
  # A provider whose one URL serves both APIs
  - name: "provider-b"
    chain-id: "TRX"
    api-interface: "rest"
    node-urls:
      - url: "https://tron-mainnet.provider-b.example"
        addons: ["solidity"]
        auth-config:
          auth-headers:
            x-api-key: "${PROVIDER_B_KEY}"
```

Then call it:

```bash
# the latest block, possibly not yet confirmed
curl -X POST http://127.0.0.1:3360/wallet/getnowblock -H 'Content-Type: application/json' -d '{}'

# the latest confirmed block
curl -X POST http://127.0.0.1:3360/walletsolidity/getnowblock -H 'Content-Type: application/json' -d '{}'
```

## Errors java-tron reports in a 200

java-tron's HTTP API answers some failures with a `200` whose body is a single `Error` member, such as `{"Error": "…"}`. On `/wallet/…`, `/walletsolidity/…` and `/walletpbft/…`, the router treats that reply as a node error rather than the answer, and tries another node where the [retry rules](../../configuration/failover/retry.md) allow it.
