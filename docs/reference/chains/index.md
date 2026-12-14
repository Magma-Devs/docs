---
title: "Supported chains"
description: "Chain-agnostic JSON specs for {{ chains.total }} chains across EVM, Cosmos/Tendermint, Solana, and more."
---

# Supported chains

Smart Router serves any chain that has a JSON [chain spec](specs.md), with no code
change and no rebuild. Use this page to find a chain and check its networks and API
protocols.

The repository ships a small spec snapshot. Pass `--use-static-spec specs/` to load it. To load other chains from the [`Magma-Devs/lava-specs`](https://github.com/Magma-Devs/lava-specs) catalog, explicitly pass its URL to `--use-static-spec`. The router does not automatically fetch the catalog without that setting.

If you are new here, read [Chain specs](specs.md) first. It explains what a spec is and
how the router loads it. Then see [Examples](examples/index.md) for ready-to-run configs
and per-chain walkthroughs: [Ethereum](ethereum.md), [Solana](solana.md),
[Bitcoin](bitcoin.md), [Hyperliquid](hyperliquid.md), [Cosmos](cosmos.md), and
[Aptos](aptos.md). [TRON](tron.md) explains its two HTTP APIs and the `solidity` add-on.

Each chain serves one or more interfaces (JSON-RPC, REST, gRPC, Tendermint RPC or
GraphQL). [Interfaces](../../interfaces/index.md) explains how the router handles each one.

## Browse chains

The catalog lists **{{ chains.total }} chains**: {{ chains.mainnet }} with a mainnet and {{ chains.testnet }} with a testnet. Search or
filter by ecosystem below. Each card shows the chain's networks (Mainnet / Testnet) and
the API protocols it exposes. The **↗** link opens the chain's spec on GitHub.

<div id="chains-explorer" data-icon-base="../../assets/chains/"></div>

## Need a chain that isn't listed?

If the chain you need is not in the catalog,
[open an issue](https://github.com/Magma-Devs/smart-router/issues) and Magma will add it.
Magma maintains the catalog. In the issue, describe the chain, the API interface
(JSON-RPC / REST / gRPC / Tendermint RPC), and one or two reference upstream nodes.
