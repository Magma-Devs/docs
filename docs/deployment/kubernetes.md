---
title: "Kubernetes"
description: "Smart Router runs on Kubernetes, and Magma Devs supports Kubernetes deployments - what a cluster needs from the router, and whom to talk to."
---

# Kubernetes

Smart Router runs on Kubernetes, and Magma Devs supports Kubernetes deployments. To run it on
your cluster, or for help with one you already run, [talk to us](https://magmadevs.com/contact).

## What a cluster needs from the router

- **Probes.** The router serves `/livez` and `/readyz` on its metrics server, which is off until
  `--metrics-listen-address` is set (for example `:7779`). `/livez` answers `200` while the
  process serves HTTP, so it suits a liveness probe. `/readyz` answers `503` while no chain is
  healthy, so it suits a readiness probe: the pod leaves the Service without restarting.
  [When readiness changes](../reference/metrics.md#when-readiness-changes) says what makes a
  chain healthy.
- **The health check stays on.** `--relays-health-enable` is on by default. With it off,
  `/readyz` answers `503` unconditionally (see [CLI flags](../reference/cli.md)).
- **The image.** `ghcr.io/magma-devs/smart-router:vX.Y.Z`, for `linux/amd64` and `linux/arm64`,
  carries the same binary as the [release](https://github.com/Magma-Devs/smart-router/releases).

## The Helm chart

Magma Devs deploys the router with its Helm chart. The chart passes `--min-relay-timeout=10s` to
every router, not the router's own `1s` default. Set it with `miscellaneous.routers.minRelayTimeout`,
or per chain with `minRelayTimeout` on a `routers[]` entry. For a method under 50 CU that is not
hanging or stateful, the `10s` window and the `30s` budget mean three or more quiet primaries use
up the budget before any backup is asked. See
[Quiet nodes](../configuration/failover/backup.md#quiet-nodes-the-window-and-the-budget).
