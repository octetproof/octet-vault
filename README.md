<p align="center">
  <a href="https://octetproof.com">
    <img src="assets/banner.png" alt="octet-vault: long-term proof storage you can verify" width="100%">
  </a>
</p>

<div align="center">

**Keep your app's location proofs for years, sealed under your own key, and verify them on your own machine.**

[![Release](https://img.shields.io/github/v/release/octetproof/octet-vault?style=flat-square&label=release)](https://github.com/octetproof/octet-vault/releases) [![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-3b82f6?style=flat-square)](#download) [![Docs](https://img.shields.io/badge/docs-vaults-a0b80a?style=flat-square)](https://octetproof.com/docs/vaults/) [![License](https://img.shields.io/badge/license-Apache--2.0-3b82f6?style=flat-square)](LICENSE) [![Stars](https://img.shields.io/github/stars/octetproof/octet-vault?style=flat-square)](https://github.com/octetproof/octet-vault)

[![Website](https://img.shields.io/badge/website-octetproof.com-0a0a0a?style=for-the-badge)](https://octetproof.com) [![Docs](https://img.shields.io/badge/docs-vaults-a0b80a?style=for-the-badge)](https://octetproof.com/docs/vaults/)

</div>

> [!IMPORTANT]
> **What Octet can and cannot read.** Each proof is sealed to a recipient key whose
> private half only you hold. Octet seals the proof when your app uploads it, so Octet
> can read it while it is in the upload buffer, at most 26 hours including backups.
> After that, only your recipient key opens it. A key you did not register shows up in `monitor` as an event you did
> not allow.

## What it is

A location proof often has to hold up years after it was made, when an auditor or a
court asks for it. Three questions matter then: is this the proof that was stored, has
anything in the vault been changed or removed since, and who could read it. Octet
Vaults answers each one with evidence you check yourself:

- **Sealed under your key.** Each proof is stored as a sealed object, encrypted with
  HPKE and X-Wing (X25519 and ML-KEM-768) to a recipient key you register. Your owner
  key signs every recipient key.
- **An append-only log.** Every change to the vault (a write, a deletion, a legal
  hold, a key change) is an event in a Merkle log. Octet signs each checkpoint of the
  log, a witness cosigns it, and an RFC 3161 timestamp and an OpenTimestamps anchor
  in Bitcoin date it.
- **Verifiable years later.** `verify` checks the object's receipt and its place in
  the log, opens it with your key and runs `octet-verify` on the proof at a
  validation time backed by those timestamps. A proof still verifies after the
  short-lived device certificates inside it have expired.
- **No readable copy at Octet after the buffer.** The key that protects the upload
  buffer copy, backups included, is destroyed 25 to 26 hours after upload. Octet
  never receives, derives or holds your recipient key's private half.
- **Your verdict.** `verify` runs `octet-verify` on your machine. Octet does not judge
  your proofs, and you decide what the verdict means for you.
- **Every check on its own line.** A check that did not run prints `NOT-CHECKED`,
  never a pass.

`octet-vault` is the command-line client for Octet Vaults. With it you:

- register your vault's keys,
- open and export sealed objects,
- verify an object, its receipt and its place in the log on your own machine,
- monitor the log on a schedule and get an alert for any key, policy or delegation
  event that is not on your allow-list.

<p align="center">
  <img src="assets/flow.svg" alt="Octet Vaults seals your app's proof under your key and records it in an append-only log. A witness cosigns the checkpoint. Years later you export and verify the proof on your own machine, and monitor raises an ALERT for a key event you did not allow." width="100%">
</p>

## Download

Each release has one binary per platform, the man pages, a `SHA256SUMS` file, its
signature `SHA256SUMS.sigstore.json`, and `octet-vault-image.txt`, the digest of that
release's monitor image:

| File | Platform |
|---|---|
| `octet-vault-<version>-aarch64-apple-darwin` | macOS, Apple silicon |
| `octet-vault-<version>-x86_64-apple-darwin` | macOS, Intel |
| `octet-vault-<version>-x86_64-unknown-linux-gnu` | Linux x86_64 (glibc) |
| `octet-vault-man.tar.gz` | Man pages, any platform |

Download the binary for your platform with `SHA256SUMS` and its signature, and check
both before the first run, as [Verify a download](#verify-a-download) shows. The
result is an `octet-vault` binary that prints `octet-vault 1.0.1`.

## Quick start

You need an Octet vault and two tokens from the Octet portal: a `vaults:admin` token
for the key setup, and a `vaults:read` token for reading and monitoring. Save each in
a file only you can read, here `admin.token` and `read.token`. Each `keygen` asks for
a passphrase for its key file. Octet creates the vault, turns on sealing once your
key is active, and sends you a policy hash for each policy change. Add each one to
`allow.txt` as a line `policy_changed <hash>`.

```sh
# 1. Your keys: an owner key, and the recipient key every object is sealed to.
octet-vault owner keygen --out owner.key
octet-vault --token-file admin.token owner set --owner-key owner.key --allow-list allow.txt
octet-vault keygen --out vault.key
octet-vault --token-file admin.token register --key vault.key --owner-key owner.key \
  --allow-list allow.txt

# 2. Find a sealed proof, and export it with its evidence and the opened proof.
octet-vault --token-file read.token list --since 2026-11-13T09:00:00Z
octet-vault --token-file read.token export <object-id> --key vault.key --out evidence

# 3. Verify the export, on any machine. For iOS, pass --app-attest-team-id and
#    --app-attest-bundle-id in place of --android-app-identity. Without your app's
#    identity the result is INCONCLUSIVE.
octet-vault verify --dir evidence --key vault.key \
  --android-app-identity <package>,<signing certificate SHA-256>

# 4. Check the log, then run this on a schedule.
octet-vault --token-file read.token monitor --state monitor-state.json \
  --allow-list allow.txt \
  --witness 'witness.octetproof.com/vaults+99265bea+BGkKndgz3F3xzByfKpUXmWMUUHH38o0GJM0Y4dxfjmBW'
```

`register` signs the recipient key with your owner key, proves to the vault that you
hold its private half, and activates it. `--allow-list` records the key events these
commands cause, so `monitor` reports only the ones you did not make. `--witness` pins
the verifier key of the witness that cosigns the production log.

> [!WARNING]
> **Back up `vault.key` and its passphrase.** Every object is sealed to this key. If
> you lose the key file or its passphrase, nobody can open your archived proofs, Octet
> included.

`--token-file` can also come from `OCTET_VAULT_TOKEN_FILE`, and the token itself from
`OCTET_VAULT_TOKEN`. `list --since` and `--until` take RFC 3339 times, such as
`2026-11-26T09:00:00Z`. `fetch` and `export` write into a new or empty directory, and
refuse one with files in it unless you add `--force`.

`verify --dir` checks a package written by `export --key` without contacting Octet.
The one exception is an Android proof whose key-attestation revocation list is in
neither the package nor the local cache: `verify` then downloads that list from the
vault. `export --key` saves the list into the package when the vault serves it.

## Tokens, passphrases and key files

The CLI checks a token before it sends one. An empty file, a token that is not a
`vaults:read` or `vaults:admin` token (`octet_read_…`), or one past its expiry is
refused with the file or variable it came from, and nothing is sent. When the vault
refuses a token, the error says what to do: `HTTP 401: … Mint a new vaults:read token
in the portal`, or `HTTP 403 insufficient_scope: … This needs a vaults:admin token`.
The CLI talks to `https://` hosts only, follows no redirect, and names the host and
the cause when it cannot reach one: `cannot reach api.octetproof.com: connection
refused`.

Each key file asks for its passphrase on the terminal, or reads it from a file or a
variable:

| Key file | Flag | Variable |
|---|---|---|
| Recipient or custodian key (`--key`, `keygen`) | `--key-passphrase-file` | `OCTET_VAULT_KEY_PASSPHRASE` |
| Owner key | `--owner-passphrase-file` (`--current-owner-passphrase-file` in `owner replace`) | `OCTET_VAULT_OWNER_PASSPHRASE` |
| Delegation root key | `--root-passphrase-file` | `OCTET_VAULT_ROOT_PASSPHRASE` |
| Auditor key | `--auditor-passphrase-file` | `OCTET_VAULT_AUDITOR_PASSPHRASE` |
| Restored key (`recovery recover`) | `--new-passphrase-file` | `OCTET_VAULT_NEW_PASSPHRASE` |

Without a terminal, in a script or a container, give the flag or the variable: the
CLI says which one when it cannot prompt. `--ykman <program>` (or `OCTET_VAULT_YKMAN`)
names the yubikey-manager executable for YubiKey PIV slots and FIDO2 security keys.

`key list` prints the vault's recipient keys: kid, fingerprint, status, when
registered, and whether your owner key signed it. `key info <file>` prints a key
file's fingerprint and how it opens, and with a token the kid the vault registered
it under. When an object is sealed to another key than the one you give, the error
names both kids and both fingerprints.

An auditor gives `--delegation` and `--auditor-key` after the command name, for
example `octet-vault list --delegation audit.bsc --auditor-key auditor.key`, and
`--grant` with `open`, `export` or `verify`.

Flags and variables renamed in 1.0.0 still work and print a note naming the new
name. The [CHANGELOG](CHANGELOG.md) lists them.

## Shell completions

`octet-vault completions <shell>` prints a completion script for bash, zsh, fish,
PowerShell or Elvish. Load it from your shell's startup file:

```sh
# zsh, in ~/.zshrc after compinit
source <(octet-vault completions zsh)

# bash, in ~/.bashrc
source <(octet-vault completions bash)

# fish, in ~/.config/fish/config.fish
octet-vault completions fish | source
```

### Man pages

`octet-vault-man.tar.gz` holds one man page per command: `octet-vault(1)`,
`octet-vault-verify(1)`, `octet-vault-owner-set(1)` and so on. Check it against
`SHA256SUMS` as you check a binary (see [Verify a download](#verify-a-download)),
then install it:

```sh
curl -fsSLO "$BASE/octet-vault-man.tar.gz"
grep " octet-vault-man.tar.gz\$" SHA256SUMS | shasum -a 256 -c -
sudo tar -xzf octet-vault-man.tar.gz -C /usr/local/share/man
man octet-vault-verify
```

The [monitor image](#monitor-image) carries the same pages in `/usr/share/man/man1`.

## How it works

```text
 1. your app             2. Octet Vaults                       3. your machine
┌────────────────┐       ┌────────────────────────────┐        ┌──────────────────────┐
│ OctetSDK makes │ proof │ seals it to your           │ sealed │ export --key, then   │
│ and signs the  │ ────► │ recipient key and logs     │ ─────► │ verify --dir: opens  │
│ proof          │       │ it. Octet signs each       │        │ it with your key,    │
│                │       │ checkpoint, a witness      │        │ checks the log, runs │
│                │       │ cosigns it, RFC 3161 and   │        │ octet-verify         │
│                │       │ OpenTimestamps date it     │        │                      │
└────────────────┘       └──────────────┬─────────────┘        └──────────────────────┘
                                        │ log
                                        ▼
                         ┌────────────────────────────┐
                         │ 4. monitor, on a schedule: │
                         │ log consistency, key       │
                         │ events, owner signatures,  │
                         │ witness cosignatures       │
                         └────────────────────────────┘
```

The vault stores ciphertext and a minimal cleartext index, and returns each sealed
object byte for byte. It writes the log event for every change before it
acknowledges the change, so you can detect a removed, replaced or backdated object
from the log and its timestamps.

`verify` judges the proof at a validation window: its upper bound is the earliest
timestamped checkpoint that contains the object. For a proof made for an upload
challenge, the lower bound is the time Octet issued that challenge. Each certificate chain in the proof is
checked inside that window, not at today's date.

Octet runs the only witness for its log today. The witness detects a log rolled back
to an earlier state, but not a split view made by Octet itself.

## Reading verify's output

`verify` prints the checks that did not pass, then its result. `--verbose` prints
every check, the passes too.

```text
verify 42424242-4242-4242-4242-424242424242
  · INFO         checkpoint-pq                  the checkpoint carries no ML-DSA-44 line, which no
                                                hybrid_required event requires yet
  · ABSENT       rfc3161                        no RFC 3161 token on this checkpoint yet
  · ABSENT       opentimestamps                 no .ots proof yet (the vault submits every 10
                                                minutes)
  · INFO         window-upper-bound             2026-11-26T14:29:06.689Z (received_at,
                                                Octet-asserted, until an anchor exists)
  · INFO         window-lower-bound             2026-07-29T11:37:21.355Z (challenge_issued_at,
                                                Octet's clock)
  · NOT-CHECKED  octet-verify/session-binding   no expected session nonce supplied; per-login
                                                binding not checked
  ✗ FAIL         octet-verify/attestation-root  at the end of the validation window
                                                [2026-07-29T11:37:21.355Z,
                                                2026-11-26T14:29:06.689Z]: key-attestation chain
                                                invalid: certificate is expired or not yet valid
  · NOT-CHECKED  android-status-list            no key-attestation status list in the bundle, so
                                                revocation is not checked
  · NOT-CHECKED  play-integrity                 no Play Integrity verdict in the bundle
  ✗ FAIL         verdict                        INVALID by octet-verify 1.11, window
                                                2026-07-29T11:37:21.355Z to 2026-11-26T14:29:06.689Z
                                                (received_at (Octet-asserted))
  ✓ 19 checks passed (--verbose lists every line)

INVALID: octet-verify/attestation-root failed
Not checked: rfc3161, opentimestamps, octet-verify/session-binding, android-status-list,
  play-integrity
```

The last two lines are the result. The first names the result and the check that
decided it. `Not checked:` lists every check that did not run. Those are not passes.

| Status | Meaning | What to do |
|---|---|---|
| ✓ **PASS** | The check ran and holds. | Nothing. |
| ✗ **FAIL** | The check ran and fails. The result is INVALID. | Treat the object as unverified, and keep the evidence directory as it is. |
| ! **ALERT** | Something to look at, for example a timestamp that came more than an hour after the event, or an escrow configuration signed by an owner key that a reset retired. With no FAIL, the result is ALERT. | Read the line's detail. A late timestamp widens the validation window. |
| ! **WARN** | The proof verifier notes something that does not reject the proof, for example a region whose geometry the proof's format does not bind. | Read the line's detail and decide whether it matters for your use. |
| · **NOT-CHECKED** | The check did not run: it needs an input you did not give, such as `--witness` or your app's identity, or this version cannot run it. | Give the input and run again. Otherwise record that this property is not established. |
| · **ABSENT** | The input does not exist yet, for example the RFC 3161 timestamp in the first minutes after sealing, or the Bitcoin anchor in the first hours. | Run `verify` again later. |
| · **INFO** | A fact the report records, with no verdict, for example the bounds of the validation window. | Nothing. |

A VALID result means the proof came from your app. Give your app's identity with
`--android-app-identity` (Android), or `--app-attest-team-id` and
`--app-attest-bundle-id` (iOS). Without it, `app-binding` is NOT-CHECKED and the
result is INCONCLUSIVE. `--any-app` accepts a proof from any app and allows VALID.
`--app-attest-environment` defaults to your vault's environment: `production` for a
release vault, `development` for a sandbox vault. `any` accepts both.

The exit status is the same for every command, `monitor` included:

| Exit status | Result | When |
|---|---|---|
| 0 | VALID | No check failed or alerted, and for `verify` the proof's signatures and its app verified. |
| 1 | INVALID | A check failed. Altered evidence, such as a changed byte in the sealed object, is a failed check. |
| 2 | ALERT | No check failed, but at least one ALERT line. |
| 3 | INCONCLUSIVE | Nothing failed or alerted, but the result is not established, for example without your app's identity, or for `retention-challenge` on an object whose retention root is not committed yet. |
| 4 | Could not run | A credential, the network, a key file, a wrong key or passphrase, a server error, or input that cannot be read. |
| 64 | Usage error | A flag or value is wrong, or `delete` was run without `--yes` where it cannot ask. |

If the checkpoint comes from another log than the one `verify` expects, one FAIL
line, `log-origin`, names the log it found and the `--log-origin` value that accepts
it. The checks that depend on the log are then NOT-CHECKED.

Times are RFC 3339, in UTC. Colour is used only when the output is a terminal, and
never when `NO_COLOR` is set.

### JSON output

With `--json`, `verify`, `verify-log`, `verify-renewal`, `retention-challenge`,
`monitor` and `export` print one JSON object that starts with the same four keys:

```json
{
  "format": "octet-vault/report/1",
  "result": "completed",
  "exit_code": 1,
  "verdict": "INVALID",
  "reason": "octet-verify/attestation-root failed",
  "deciding_check": "octet-verify/attestation-root",
  "not_checked": ["rfc3161", "opentimestamps", "octet-verify/session-binding",
                  "android-status-list", "play-integrity"],
  "title": "verify 42424242-4242-4242-4242-424242424242",
  "checks": [
    { "name": "receipt", "status": "PASS", "detail": "..." }
  ],
  "proof_verdict": "INVALID",
  "verifier": "octet-verify 1.11"
}
```

`verdict` is the overall result. `verify` adds `proof_verdict`, the proof verifier's
own verdict, which can be VALID while a check of the log fails. `export` adds
`directory` and `written`, the files it wrote. Check names are unique: a second check
of the same kind is named `<name>#2`. A command that could not run prints its error
on stderr as JSON instead:

```json
{
  "format": "octet-vault/error/1",
  "result": "could-not-run",
  "exit_code": 4,
  "verdict": null,
  "error": "wrong passphrase, or the key file was altered"
}
```

A usage error has `"result": "usage-error"` and exit status 64. The JSON Schema for
both is [`schema/report-1.schema.json`](schema/report-1.schema.json).

For an escrowed object, `escrow-config-owner` says when the vault accepted the escrow
configuration and where that time comes from: `log-proven` when the configuration's
log event is in the anchored checkpoint, `vault-stated` when only the vault says so.
The owner-key history it checks against is the vault's word unless you name your
owner keys with `--owner-fingerprint <hex>` (repeatable): the signer must then be one
of them, or the line fails.

## Verify a download

Verify the signature of `SHA256SUMS` before you run a binary. When a release is
published, this repository's `sign-release.yml` workflow signs `SHA256SUMS` with
[Sigstore](https://www.sigstore.dev/) keyless signing, so the signing certificate
names that workflow and the exact release tag. You need
[cosign](https://docs.sigstore.dev/cosign/system_config/installation/) 2.x.

```sh
VERSION=1.0.1
FILE=octet-vault-$VERSION-aarch64-apple-darwin
IDENTITY="https://github.com/octetproof/octet-vault/.github/workflows/sign-release.yml@refs/tags/v$VERSION"
BASE=https://github.com/octetproof/octet-vault/releases/download/v$VERSION
for f in "$FILE" SHA256SUMS SHA256SUMS.sigstore.json; do curl -fsSLO "$BASE/$f"; done

cosign verify-blob --bundle SHA256SUMS.sigstore.json \
  --certificate-identity "$IDENTITY" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  SHA256SUMS                                     # must print "Verified OK"
grep " $FILE\$" SHA256SUMS | shasum -a 256 -c -  # must print "$FILE: OK"

chmod +x "$FILE" && mv "$FILE" octet-vault
./octet-vault -V                                 # octet-vault 1.0.1
```

`octet-vault --version` also prints the commit it was built from, the target, the
build date and the IDs of the [pinned roots](#pinned-roots).

A signature from any other workflow, repository or tag fails the `cosign` step.

The macOS binaries are signed with Octet's Apple Developer ID and notarized by
Apple. A bare binary cannot carry the notarization ticket, so macOS checks it with
Apple online at the first start.

## Pinned roots

Every release pins the vault roots from Octet's offline key ceremony of 2026-10-19.
The CLI accepts a vault's signing keys only when one of these roots certifies them:

- root A `f1a3940732a184471b18c41b6bf152f2e14ffa3fab34f408db1e1eb54a6cc8ea`
- root B `7ab67cd256d2320221859fd5c75870602c5b214af1a48a3307d0e42e14407966`

## Monitor action

[`action/`](action/) runs `octet-vault monitor` on a GitHub Actions schedule. It
downloads the release you name from this repository, verifies it as above, and fails
the job on an ALERT line or a failed check. See [action/README.md](action/README.md).

```yaml
- uses: octetproof/octet-vault/action@v1.0.1
  with:
    version: 1.0.1
    token: ${{ secrets.OCTET_VAULT_TOKEN }}
```

## Monitor image

The same CLI is published as a container image, `ghcr.io/octetproof/octet-vault`, for
running `monitor` outside GitHub Actions. Each release names its image by digest in
`octet-vault-image.txt`, which is listed in `SHA256SUMS`, and the same workflow signs
that digest. With `SHA256SUMS` verified as above:

```sh
curl -fsSLO "$BASE/octet-vault-image.txt"
grep " octet-vault-image.txt\$" SHA256SUMS | shasum -a 256 -c -
IMAGE="$(cat octet-vault-image.txt)"   # ghcr.io/octetproof/octet-vault@sha256:...

cosign verify "$IMAGE" \
  --certificate-identity "$IDENTITY" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com > /dev/null
docker pull "$IMAGE"
```

The entrypoint is `octet-vault monitor`. The credential comes from the environment or
a mounted secret, never from the image:

```sh
docker run --rm \
  -e OCTET_VAULT_TOKEN \
  -v "$PWD/state:/state" -v "$PWD/allow.txt:/config/allow.txt:ro" \
  "$IMAGE" \
  --state /state/state.json --allow-list /config/allow.txt
```

`OCTET_VAULT_NOTIFY_WEBHOOK` and `OCTET_VAULT_NOTIFY_SECRET` set the webhook, as in
the action. The exit status is `monitor`'s: 0 clean, 1 a failed check, 2 ALERT
lines, 4 the run could not complete (for example a token, the network, an
allow-list file that does not exist, or a notification that could not be sent). A
bind-mounted state directory must be writable by uid
65532, or run the container with `--user`.

## Documentation

- [Octet Vaults docs](https://octetproof.com/docs/vaults/): concepts, the CLI and its
  check lines.
- [`action/README.md`](action/README.md): the monitor action's inputs, state and
  webhook.
- [`CHANGELOG.md`](CHANGELOG.md): the changes in each release.

## About this repository

This repository holds the octet-vault release binaries (under Releases), the monitor
GitHub Action and their documentation. Each release is one commit, tagged with its
version. Bug reports and questions are welcome as issues.

## Security

Report a vulnerability privately to security@octetproof.com, not in an issue. See
[SECURITY.md](SECURITY.md).

## License

The `octet-vault` CLI, its container image and the monitor action are licensed
under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE).

The CLI and the image include third-party open source software. Their licences
and notices are in [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES), which is also in
the image at `/usr/share/doc/octet-vault/`.
