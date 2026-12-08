---
title: "Bitcoin"
description: "Run Smart Router for Bitcoin: example config and supported JSON-RPC methods."
---

# Bitcoin

Smart Router serves Bitcoin mainnet over Bitcoin Core JSON-RPC. This page covers the supported methods, the example config, and how to connect a client.

## Endpoint

| | |
|---|---|
| Default port | `3360` (override per `endpoints[]` entry) |
| Calling convention | `POST /` with a JSON-RPC body |
| Interfaces | [`jsonrpc`](../../interfaces/jsonrpc.md) |
| `chain-id` | `BTC` |
| Spec | [`specs/btc.json`](https://github.com/Magma-Devs/smart-router/blob/main/specs/btc.json) |

## Supported method families

Bitcoin uses Bitcoin Core's JSON-RPC, not the Ethereum one.

| Family | Examples |
|---|---|
| Blocks | `getblockcount`, `getblockhash`, `getblock`, `getblockheader`, `getbestblockhash`, `getblockchaininfo` |
| Transactions | `getrawtransaction`, `decoderawtransaction`, `sendrawtransaction`, `gettxout` |
| Network / node | `getnetworkinfo`, `getmempoolinfo`, `estimatesmartfee`, `getmininginfo` |

The spec file linked above has the full method list.

## Run this example

The repo has a ready-to-run config at [`config/smartrouter_examples/smartrouter_bitcoin.yml`](https://github.com/Magma-Devs/smart-router/blob/main/config/smartrouter_examples/smartrouter_bitcoin.yml). It uses a single public upstream on PublicNode (`bitcoin-rpc.publicnode.com`) and needs no API key. Bitcoin Core's JSON-RPC has no websocket surface, so the example is HTTP-only and has no subscriptions to miss:

=== "Docker Compose"

    ```bash
    SR_CONFIG=config/smartrouter_examples/smartrouter_bitcoin.yml \
      docker compose -f docker/docker-compose.yml up --build
    ```

=== "Local binary"

    ```bash
    smartrouter config/smartrouter_examples/smartrouter_bitcoin.yml \
      --use-static-spec specs/
    ```

Then call it:

```bash
# current block height
curl -X POST http://127.0.0.1:3360 \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"1.0","method":"getblockcount","params":[],"id":1}'
```

## Connect a client

=== "curl"

    ```bash
    # block hash at height 800000
    curl -X POST http://127.0.0.1:3360 \
      -H 'Content-Type: application/json' \
      -d '{"jsonrpc":"1.0","method":"getblockhash","params":[800000],"id":1}'
    ```

=== "Python (requests)"

    ```python
    import requests
    r = requests.post(
        "http://127.0.0.1:3360",
        json={"jsonrpc": "1.0", "method": "getblockchaininfo", "params": [], "id": 1},
    )
    print(r.json()["result"]["blocks"])
    ```

To use your own upstreams, edit the `node-urls` in the config. See [The config file](../../configuration/config-file.md).
