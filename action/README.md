# Octet Vaults monitor action

Runs `octet-vault monitor` against your Octet vault from a GitHub Actions schedule.
The job fails when the run reports an ALERT line or a failed check, and it can post
a signed summary to a webhook.

The action downloads the `octet-vault` release you name from
`octetproof/octet-vault`, and checks the signature of `SHA256SUMS` before it runs
the binary. The signature must come from this repository's `sign-release.yml`
workflow for exactly that version. The monitor state (the last verified checkpoint and the next event index)
is kept in the GitHub Actions cache of your repository.

## Use

```yaml
name: Vault monitor
on:
  schedule:
    - cron: '17 * * * *'   # hourly
  workflow_dispatch:

jobs:
  monitor:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4   # for the allow-list
      - uses: octetproof/octet-vault/action@v1.0.0
        with:
          version: 1.0.0
          token: ${{ secrets.OCTET_VAULT_TOKEN }}
          allow-list: vault/allow.txt
          notify-webhook: ${{ secrets.VAULT_WEBHOOK_URL }}
          notify-secret: ${{ secrets.VAULT_WEBHOOK_SECRET }}
```

Use a read token (`vaults:read`) for `token`. The action never needs the admin
scope.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `version` | required | The `octet-vault` release, for example `1.0.0`. |
| `token` | required | The `octet_read_` credential, from a repository secret. |
| `allow-list` | none | Path to your allow-list. Without it, every key event, policy change and delegation event is an ALERT. |
| `witnesses` | none | Witness verifier keys to require, one per line. |
| `min-cosignatures` | all | How many of those witnesses must have cosigned. |
| `state-key` | `octet-vault-monitor` | Cache key prefix for the state. Use one per vault. |
| `notify-webhook` | none | URL that receives the summary. |
| `notify-secret` | none | Shared secret for the `Octet-Signature` header. |
| `notify-always` | `false` | Also notify after a clean run. |

The output `exit-code` is the run's exit status: 0 clean, 1 a failed check, 2 ALERT
lines, 4 the run could not complete (the credential, the network, a server error, or
a notification that could not be sent).

## The state

The state lives in the Actions cache under `<state-key>--<run id>`, and each run
restores the newest one. GitHub evicts a cache entry that nobody reads for 7 days.
If that happens, the next run starts from the start of the log: it reads every event
again and checks the whole log against the current checkpoint. With an allow-list
that covers your past events, that run is clean.

## The webhook

On an ALERT, a failed check or an error, the CLI posts JSON to `notify-webhook`.
The format is described on the monitoring page of the Octet Vaults documentation.
With `notify-secret`, the request carries
`Octet-Signature: t=<unix seconds>,v1=<hex HMAC-SHA256(secret, "<t>.<raw body>")>`.
Recompute it over the raw request body, compare in constant time, and reject a `t`
more than five minutes old.
