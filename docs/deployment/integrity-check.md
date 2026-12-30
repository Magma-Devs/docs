---
title: "Node Integrity Check"
description: "Compare your own nodes with outside nodes every hour, get an alert when one differs, and keep a signed record of every run."
---

# Node Integrity Check

The Node Integrity Check shows whether your own nodes hold the real chain. It is a small
service that runs next to Smart Router. Every hour by default, for each chain, it compares
the hash of one final block on your nodes with nodes run by outside companies.

- **A node differs:** you get a tamper alert that names the node, the block and both hashes.
- **All is fine:** you get a signed record, which you can show to an auditor.
- **The check could not compare:** you get an alert that says so. It never looks like a pass.

It only reads. It never changes your routing and never touches a node. It is off until you
turn it on.

!!! note "Getting the check"
    The image of the check is private. [Talk to us](https://magmadevs.com/contact) to get
    access and the version to use.

!!! note "Not the same as Integrity"
    [Integrity](../configuration/failover/integrity.md) is a feature inside the router. It
    skips nodes that are behind the chain. The Node Integrity Check is a separate service
    that looks for a node with a *different* chain.

## How a run works

1. **Pick a block.** The check asks for the newest block and steps back by the chain's
   finality number, and always by at least 30 seconds. On Ethereum that is 8 blocks.
2. **Ask the outside nodes.** With [cross-validation](../configuration/failover/cross-validation.md),
   two outside nodes must give the same hash. If they do not, nobody is accused.
3. **Ask each of your nodes.** Each one is asked by name, with no cache and no move to
   another node.
4. **Compare.** If a node differs, both sides are read once more.
5. **Write a signed record**, and an alert if one is needed.

All reads go through the router, so the keys of your nodes stay in one place.

## Before you start

- Smart Router **v1.8.2 or newer**.
    - Use v1.8.5 or newer on chains where nodes send different values in other fields of a
      block, for example BNB Chain.
    - Use v1.8.6 or newer if one of your own nodes is a
      [backup](../configuration/failover/backup.md).
- **Two or more outside nodes per chain**, from different companies. A third gives room when
  one is slow or refuses a request.
- Outside nodes with a plan that allows regular requests. Free public nodes often answer
  "too many requests", and the run is then "not verified".
- Outside nodes listed under `direct-rpc`. An outside node under `backup-direct-rpc` takes no
  part.
- A way out to `codeload.github.com`, where the check reads the
  [chain specs](../reference/chains/specs.md).

!!! warning "Your normal traffic can reach the outside nodes too"
    They are primary nodes of the router. Consider this when you pay per request.

## Create the signing key

The check signs every record and alert. You create the key and keep it.

```bash
openssl genpkey -algorithm ed25519 -out signing-key.pem
openssl pkey -in signing-key.pem -pubout -out public.pem
```

Keep `signing-key.pem` secret. Give `public.pem` to anyone who needs to check a record, for
example your auditor.

!!! note "On a Mac"
    The `openssl` that comes with macOS does not know this kind of key. Use the one from
    Homebrew.

## Set it up with Helm

Store the key as a Secret:

```bash
kubectl create secret generic integrity-check-signing-key \
  --from-file=signing-key.pem -n <namespace>
```

Mark your nodes and turn the check on in `values.yaml`. Use chart 6.60.0 or newer.

```yaml
routers:
  - id: ethereum
    nodes:                         # keep the other settings of each node
      - name: my-node
        group_label: internal      # your own node: it is checked
      - name: outside-company-a
        group_label: external      # an outside node: the reference
      - name: outside-company-b
        group_label: external

integrityCheck:
  enabled: true
  deployment: prod-eu              # a name you choose. It is part of every record
  image:
    tag: "<version>"
  imagePullSecrets:
    - name: <registry-secret>
  signingKey:
    secretName: integrity-check-signing-key

miscellaneous:
  images:
    smart-router:
      version: v1.8.7              # v1.8.2 or newer
```

The chart fills in the address and the config file of every router. A change under
`integrityCheck` restarts only the check. A change of a node's `group_label` restarts that
router.

Then [test the setup](#test-the-setup).

## Set it up without Helm

Add `group-label: internal` or `group-label: external` to each node under
[`direct-rpc`](../configuration/config-file.md#direct-rpc-upstream-nodes) in the router's
config file. Then write a settings file for the check:

```yaml
deployment: prod-eu
routers:
  ethereum:                                  # a name you choose for this router
    config: /etc/smart-router/ethereum.yml   # the router's own config file
    urls:
      jsonrpc: http://127.0.0.1:3360         # where the router listens
```

- **`config`** tells the check which nodes there are, and which are yours.
- **`urls`** tells the check where to send its requests: to the router, not to a node.
- Each router entry must serve one chain.

```bash
export INTEGRITY_CHECK_SIGNING_KEY_FILE=$PWD/signing-key.pem
integrity-check validate settings.yml     # test the setup
integrity-check run --once settings.yml   # one run, to try it out
integrity-check run settings.yml          # keep running
```

`run --once` is only for trying the check. It does not record missed runs.

## Test the setup

`validate` checks the settings and does no run. With Helm:

```bash
kubectl exec deploy/integrity-check -n <namespace> -- \
  /bin/integrity-check validate /etc/integrity-check/settings.yml
```

| Line starts with | Meaning |
| --- | --- |
| `ok` | This part works |
| `PROBLEM` | A run would not work. The line says how to fix it |
| `UNKNOWN` | The block hash could not be read, for example because your node is down. Try again later |

## Settings

| Helm (`integrityCheck.`) | Settings file | Default | What it does |
| --- | --- | --- | --- |
| `deployment` | `deployment` | none, required | The name of this installation |
| `interval` | `interval` | `1h` | How often a run happens. Runs are at fixed times, for example on every full hour in UTC |
| `minAgree` | `min-agree` | `2` | How many outside nodes must give the same hash |
| `maxAsked` | `max-asked` | `2` | How many outside nodes the router may ask |
| `notVerifiedAfterRuns` | `not-verified-after-runs` | `1` | The first "not verified" alert comes after this many runs in a row |
| `specsUrl` | `specs-url` | the public chain specs | Where the chain specs are read from, as a link to a `.tar.gz` archive |

`minAgree`, `maxAsked` and `notVerifiedAfterRuns` can also be set for one router, under
`routers[].integrityCheck` in Helm or in the router's entry of the settings file.
`enabled: false` in the same place turns the check off for that router.

!!! warning "If your router uses its own chain specs"
    The check does not see that. Set `specsUrl` to the same version, for example
    `https://codeload.github.com/<org>/<repo>/tar.gz/refs/heads/<branch>`. Otherwise the check
    uses the public specs, and the finality number can differ.

## Read the results

The check writes one JSON line per record and per alert to its error output (stderr), like
the router's logs. With Helm, see them with `kubectl logs deploy/integrity-check`.

A record has a `status`:

| `record.status` | Meaning |
| --- | --- |
| `compared` | The run happened. Look at the result of each node |
| `not run` | The run did not happen, for example because the check was off |
| `not configured` | The chain cannot be checked as it is set up, for example because it has no outside node |

**`compared` does not mean that all is fine.** Each entry in `record.checked_nodes` has its own
`result`:

| `result` | Meaning | What to do |
| --- | --- | --- |
| `match` | The node has the same hash as the outside nodes | Nothing |
| `tampered` | The node differed twice, and the outside nodes agreed both times | Investigate now |
| `unstable` | The node differed once, then matched | Watch the node |
| `not verified` | No safe comparison was possible | Read `reason` and `cause` |

A tamper alert is a strong sign, not a verdict. The cause can be a changed node, a node on an
old fork, or a broken database. If `every_checked_node_differs` is true, a fork or a bug in the
node software is more likely than a change to each node.

## Send alerts to your team

The check sends nothing itself. Your log collector carries the lines, and you build the alert
in your own log tool:

| You want | Match on |
| --- | --- |
| Every alert | `event` is `integrity_alert` |
| Only tamper alerts | `alert.alert` is `tamper` |
| The evidence | `event` is `integrity_record` |

A "not verified" alert comes on every run until the node is compared again.

Also alert when **no** `integrity_record` has arrived for longer than your interval. A check that
is down writes nothing until it is back.

## Prove that a record was not changed

```bash
integrity-check verify public.pem < lines.jsonl
```

Each record and alert is reported as `valid` or `NOT VALID`. For the proof to hold:

- **Your log collector must not change the lines.** It may add its own labels next to the fields.
  A rule that masks values that start with `/` breaks some records on Cosmos chains, because a
  block hash there can start with `/`. The lines hold no secrets, so they need no masking.
- **Nobody should have both** the private key and the right to edit the log store.
- **Keep the lines as long as your auditor needs them.** The check keeps no copy.

A signature does not show that a record was deleted. The runs are at fixed times, so a missing
record shows as a gap.

## When a result is "not verified"

| `reason` or `cause` | What to check |
| --- | --- |
| `the node did not answer` | Is your node up? |
| `the node does not have the block` | Is your node behind the chain? |
| `HTTP 429` | The node refuses requests because there are too many. Check its plan |
| `the outside sources do not agree` | See which outside node differs in the record |
| `insufficient-capacity` | The router did not find enough outside nodes that it can ask. Add a third |
| `PROVIDER_UNAVAILABLE` | The router has taken the node out for now. For a backup node, check that the router is v1.8.6 or newer |
| `the reply did not prove which node answered` | Does the router have its own cross-validation policy on the call that reads a block? `validate` finds it |

## Limits

- **It checks the block hash only.** A match proves the block history of a node. It does not
  prove every balance or receipt that the node returns.
- **It trusts the outside nodes when they agree.** Choose different companies, and node software
  that differs, where you can.
- **One outside node is a weak setup.** Set `minAgree` and `maxAsked` to 1 for that router. A
  difference is then "not verified", never "tampered".
- **A chain with no outside node** cannot be checked. Turn the check off for its router.
- **Kaspa is not supported**, because one height can hold several blocks. Turn the check off for
  its router.
- **A chain that is served only over gRPC or GraphQL** cannot be read yet.
