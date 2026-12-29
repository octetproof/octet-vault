# Changelog

Each release of `octet-vault` has a section here. The section is also the release's
notes and the message of its commit in this repository.

## [1.1.0]

### Downloads

- Binaries for macOS (Apple silicon and Intel) and Linux x86_64 (glibc), with
  `SHA256SUMS` and its Sigstore bundle `SHA256SUMS.sigstore.json`. The bundle is
  signed by this repository's `sign-release.yml` workflow at the tag `v1.1.0`.
- The macOS binaries are signed with Octet's Apple Developer ID and notarized by
  Apple.
- The monitor image `ghcr.io/octetproof/octet-vault:1.1.0`, signed by digest. The
  digest is in `octet-vault-image.txt`, which `SHA256SUMS` lists.
- The monitor GitHub Action, `octetproof/octet-vault/action@v1.1.0`.
- `LICENSE`, `NOTICE`, `THIRD_PARTY_LICENSES` and `octet-vault-man.tar.gz`, as in
  1.0.0.

### Added

- Post-quantum vault roots. Octet's vault roots can be joined by post-quantum roots
  (SLH-DSA-SHAKE-128s), so that a signing key is certified by an Ed25519 root and a
  post-quantum root together. 1.1.0 checks these certificates and the log events
  that introduce the new roots. No post-quantum root is pinned in this release, so
  nothing changes for a vault today; a later release pins them.
  - `verify` and `verify-log` read version 2 root certificates. The
    `root-certificates` line names both roots that certified a key, and says when
    the log already required both signatures.
  - Once the log requires both signatures, a key certified by a post-quantum root
    passes only when the log introduced that root first, with a `root_added` event
    logged before the certificate.
  - A root replacement signed with both kinds of root must keep the replaced
    root's algorithm.
- `monitor` has a `root-events` line. It lists each root the log adds
  (`root_added`, and whether this release pins that root), each root replacement
  (`root_replaced`), and the point from which the log requires both kinds of root
  signature (`root_hybrid_required`). The line is a FAIL when:
  - a `root_added` event does not match a statement the vault serves, or that
    statement does not verify (`pq_root_not_added`, `bad_root_added`);
  - a `root_hybrid_required` event is for another log;
  - a key is certified after `root_hybrid_required` by a pinned post-quantum root
    whose `root_added` event comes after the certificate
    (`pq_root_added_after_certificate`);
  - a `root_replaced` event matches no replacement the vault serves (next section).

  The line also says when a pinned post-quantum root has no `root_added` event yet,
  and when it could only check against the pinned roots. A log with none of these
  events has no `root-events` line.

### Changed

- A logged root replacement that the vault does not serve is now a FAIL,
  `replacement_not_served`: on `root-certificates` in `verify` and `verify-log`, and
  on `root-events` in `monitor`. Without the replacement, which root was replaced is
  unknown, so the replaced root could stay trusted. This applies to every root
  replacement, also those signed with Ed25519 alone: a vault that logs a
  replacement and stops serving it now fails these checks.
- `fetch`, `export` and `verify` read the escrow configuration of an escrowed object
  from the object itself. An auditor with a delegation that may read the object now
  gets the configuration too, so `escrow-config`, `escrow-config-owner` and
  `escrow-config-logged` run for an auditor instead of showing NOT-CHECKED. When the
  vault does not serve the configuration to the credential, the lines are
  NOT-CHECKED, as before.

### Security

- The working memory of the Argon2id derivation that opens a passphrase-protected
  key file is now wiped after use.
- Updated dependencies for RUSTSEC-2026-0649, RUSTSEC-2026-0650 (`serde_json`),
  RUSTSEC-2026-0662 (`p521`) and RUSTSEC-2026-0729 (`tiny_http`). The `p521`
  advisory concerns ECDSA signing, which `octet-vault` does not use. `tiny_http` is
  the server of `blind-index serve`, which puts no request data in a response
  header.

The pinned vault roots and keys are unchanged.

## [1.0.2]

### Downloads

- Binaries for macOS (Apple silicon and Intel) and Linux x86_64 (glibc), with
  `SHA256SUMS` and its Sigstore bundle `SHA256SUMS.sigstore.json`. The bundle is
  signed by this repository's `sign-release.yml` workflow at the tag `v1.0.2`.
- The macOS binaries are signed with Octet's Apple Developer ID and notarized by
  Apple.
- The monitor image `ghcr.io/octetproof/octet-vault:1.0.2`, signed by digest. The
  digest is in `octet-vault-image.txt`, which `SHA256SUMS` lists.
- The monitor GitHub Action, `octetproof/octet-vault/action@v1.0.2`.
- `LICENSE`, `NOTICE`, `THIRD_PARTY_LICENSES` and `octet-vault-man.tar.gz`, as in
  1.0.0.

### Security

- `verify`, `verify-log` and `monitor` could accept a log checkpoint that was not
  signed by a certified Octet key. When the list of the vault's signing keys named
  the same key ID twice, for two different keys, the checkpoint's signature could be
  checked with one key while the root certificate and the key pin were checked for
  the other. A server, or whoever hands you an evidence directory, could use this to
  make a forged checkpoint, and the log contents it states, pass. Object receipts
  were not affected. 1.0.1 and every earlier release are affected.

  Now:
  - A signing-key list that names a key ID more than once is invalid. The
    `signing-key-history` line is a FAIL that names the key ID, every check that
    relies on a signing key fails, and the result is INVALID (exit status 1).
  - The root certificate and the pin are checked for the exact key that verified
    each signature.

  Genuine evidence still verifies. To check evidence you verified with an earlier
  release, run 1.0.2 on it again.

The pinned vault roots and keys are unchanged.

## [1.0.1]

### Downloads

- Binaries for macOS (Apple silicon and Intel) and Linux x86_64 (glibc), with
  `SHA256SUMS` and its Sigstore bundle `SHA256SUMS.sigstore.json`. The bundle is
  signed by this repository's `sign-release.yml` workflow at the tag `v1.0.1`.
- The macOS binaries are signed with Octet's Apple Developer ID and notarized by
  Apple.
- The monitor image `ghcr.io/octetproof/octet-vault:1.0.1`, signed by digest. The
  digest is in `octet-vault-image.txt`, which `SHA256SUMS` lists.
- The monitor GitHub Action, `octetproof/octet-vault/action@v1.0.1`.
- `LICENSE`, `NOTICE`, `THIRD_PARTY_LICENSES` and `octet-vault-man.tar.gz`, as in
  1.0.0.

### Fixed

- `retention-challenge` now follows the exit status contract when the vault does not
  answer a challenge. In 1.0.0 every error answer except
  `409 retention_root_pending` was a FAIL line and exit status 1 (INVALID), so a rate
  limit or a server fault read as evidence against the vault. Now:
  - `500 blob_missing` is still a FAIL on `retention-answer` and exit status 1: the
    vault says the object's blob is gone.
  - `409 retention_root_pending` is not a FAIL: the `retention-root` line is
    ABSENT, and the result INCONCLUSIVE (next item).
  - Every other error answer says nothing about the object, so the command could
    not run: exit status 4, and with `--json` an `octet-vault/error/1` object on
    stderr. This covers `429 retention_challenge_rate_limited`, a refused
    credential (`401`, `403`), an object deleted since it was read (`404`) and any
    other server error. A rate limit names when to retry, for example
    `the server is rate-limiting retention challenges for this vault: retry after
    60 s`.
- `retention-challenge` on an object whose retention root is not committed yet
  (`409 retention_root_pending`) is now INCONCLUSIVE, exit status 3. In 1.0.0 it
  was VALID, exit status 0, although nothing was challenged. The `retention-root`
  line is ABSENT, and the text says to retry after the root is committed, or to
  check a local copy with `--full --blob`. With `--json` the report's `verdict` is
  `INCONCLUSIVE` and its `exit_code` 3.
- `monitor --retention-sample` now fails an object's retention line only when the
  vault answers `500 blob_missing`. In 1.0.0 every error answer other than a rate
  limit, `403`, `404` and `409 retention_root_pending`, such as a `503` or a `400`,
  failed the line and the run (exit status 1). Now it leaves that object
  NOT-CHECKED, with a note naming the HTTP status and code. A rate limit
  still ends the sampling for that run with NOT-CHECKED, never a FAIL, and an
  object whose retention root is not committed yet is still ABSENT. Neither
  raises an ALERT or changes the exit status.

The pinned vault roots and keys are unchanged.

## [1.0.0]

The first stable release of `octet-vault`, the command-line client for Octet Vaults.
The CLI, its container image and the monitor action are licensed under the Apache
License, Version 2.0. Verify a download before you run it: see "Verify a download"
in the README.

### Downloads

- Binaries for macOS (Apple silicon and Intel) and Linux x86_64 (glibc), with
  `SHA256SUMS` and its Sigstore bundle `SHA256SUMS.sigstore.json`. The bundle is
  signed by this repository's `sign-release.yml` workflow at the tag `v1.0.0`.
- The macOS binaries are signed with Octet's Apple Developer ID and notarized by
  Apple. A bare binary cannot carry the notarization ticket, so macOS checks it with
  Apple online at the first start.
- The monitor image `ghcr.io/octetproof/octet-vault:1.0.0`, signed by digest. The
  digest is in `octet-vault-image.txt`, which `SHA256SUMS` lists.
- The monitor GitHub Action, `octetproof/octet-vault/action@v1.0.0`.
- `LICENSE`, `NOTICE` and `THIRD_PARTY_LICENSES`, the licences and notices of the
  open source components in the CLI. The image carries all three in
  `/usr/share/doc/octet-vault/`.
- `octet-vault-man.tar.gz`, one man page per command, listed in `SHA256SUMS`. The
  image carries the same pages in `/usr/share/man/man1`.

### Pinned roots

The CLI accepts a vault's signing keys only when one of the vault roots from Octet's
offline key ceremony of 2026-10-19 certifies them:

- root A `f1a3940732a184471b18c41b6bf152f2e14ffa3fab34f408db1e1eb54a6cc8ea`
- root B `7ab67cd256d2320221859fd5c75870602c5b214af1a48a3307d0e42e14407966`

Signing keys are also checked against the keys pinned for the log they sign. A key
that is not pinned for the log fails the `root-certificates` check, naming the key
and the log. For a log with no pinned keys, set with `--log-origin`, the check shows
`NOT-CHECKED`.

### Keys

- `keygen` writes an X-Wing (X25519 and ML-KEM-768) recipient key to a
  passphrase-encrypted key file. Every object is sealed to a recipient key.
- `owner keygen`, `owner set`, `owner replace` and `owner history` create the Ed25519
  owner key, set it as the vault's first owner key, replace it with a signature from
  the current key, and print and check the chain. `owner sign-key` signs a registered
  recipient key again, for example after an operator reset.
- `register` signs a recipient key with the owner key, from a key file or a YubiKey
  PIV slot, proves to the vault that you hold its private half, and activates it.
  `key retire` and `key revoke` end a key's use.
- `key wrap` protects a key file with FIDO2 security keys, and `key unwrap-info` shows
  how a key file opens.
- `recovery public-key`, `recovery transfer` and `recovery recover` restore a
  recipient key from the shares of its custodians.

### Read and verify

- `list`, `fetch`, `open` and `export` find, download and open sealed objects.
  `export --key` writes a self-contained evidence directory that includes the opened
  proof.
- `verify` checks an object end to end: its receipt, its log event and inclusion, the
  signed, cosigned and timestamped checkpoint, opening the object with your key, and
  `octet-verify` on the proof inside its validation window. `verify --dir` checks an
  export without contacting Octet. A check that did not run is `NOT-CHECKED`, never
  a pass.
- `verify` prints the checks that did not pass, then its result: VALID, INVALID,
  ALERT or INCONCLUSIVE, the check that decided it, and a `Not checked:` line.
  `--verbose` prints every check. Lines carry ✓, ✗ and ! markers, in colour on a
  terminal unless `NO_COLOR` is set. Times are RFC 3339 in UTC, long details wrap,
  and lines that do not apply to the proof's platform are left out.
- A VALID result means the proof came from your app. Without
  `--android-app-identity` (Android), or `--app-attest-team-id` and
  `--app-attest-bundle-id` (iOS), `app-binding` is NOT-CHECKED and the result is
  INCONCLUSIVE. `--any-app` accepts a proof from any app.
- `--app-attest-environment` defaults to your vault's environment: `production` for
  a release vault, `development` for a sandbox vault. `any` accepts both.
- A checkpoint from another log than the one `verify` expects is one FAIL line,
  `log-origin`, that names the log found and the `--log-origin` value for it.
- Altered evidence, such as a changed byte in the sealed object or a changed
  `content_hash`, gives FAIL lines and INVALID. `verify` does not stop with an error
  for it.
- For an escrowed object, `verify` checks the escrow configuration it was sealed
  under, on three lines. `escrow-config`: the configuration is this vault's and the
  one the object names. `escrow-config-owner`: the owner signature verifies with the
  owner key that was current when the vault accepted the configuration.
  `escrow-config-logged`: the vault logged the configuration, and the event is in
  the anchored checkpoint. Configurations that bind the owner key (version 2) verify
  as well. `fetch` and `export` save what these checks need, so `verify --dir` runs
  them offline.
- `escrow-config-owner` says where the time the vault accepted the configuration
  comes from: `log-proven` when the configuration's log event is in the anchored
  checkpoint, `vault-stated` when only the vault says so. `verify --owner-fingerprint
  <hex>` (repeatable) names your owner keys by their SHA-256 fingerprint: the
  configuration's signer must be one of them, or the line fails. Without it, the line
  says the owner-key history is the vault's word.
- A configuration signed by an owner key that a later reset retired passes, naming
  the reset, when the vault accepted it before the reset. It raises an ALERT when the
  vault accepted it after the reset, or when the reset's reason is
  `owner_key_compromised`.
- A FAIL on `escrow-config`, `escrow-config-owner` or `escrow-config-logged` makes the
  verdict INVALID for every kind of object, and `verify` exits 1. An ALERT on them,
  with no FAIL, exits 2.
- `--android-app-identity` pins your Android app (package and signing certificate
  SHA-256, with or without colons), and `--app-attest-team-id` with
  `--app-attest-bundle-id` pins your iOS app. Android key-attestation status lists
  are cached locally.
- `verify` runs `octet-verify` 1.11.0. `octet-verify/timestamp-binding` passes when
  `octet-verify/device-attestation-sig` passes and the proof's timestamp is at most
  30 seconds before its signed stage time, because the device-key signature covers
  that timestamp. Proofs from Octet SDK 3 no longer show a false WARN there. An iOS
  App Attest assertion must be bound to the proof's signing key, as every Octet SDK
  from 2.0.0 makes it.
- `verify-log` checks the log evidence alone, and `verify-renewal` checks the archive
  renewal chain of an anchored checkpoint. `verify-log --state` saves a newer
  checkpoint to the state file only with a consistency proof, so `verify-log --dir`
  reads the state file and does not change it.
- `verify`, `verify-log` and `monitor` with `--base-url` (or `OCTET_VAULT_URL`) on
  another host than Octet's need `--log-origin` (or `OCTET_VAULT_LOG_ORIGIN`) for the
  log that host serves, and exit 64 without it.
- `retention-challenge` asks the vault to show it still holds an object without
  downloading it.
- Decision records and policy bundles verify with the policy engine's keys or key
  histories (`--engine-receipt-keys`, `--engine-policy-keys` and the history and
  anchor options). `recompute` exports a decision record, verifies it and runs the
  policy engine's `opl-recompute` on the same package.
- `blind-index keygen`, `blind-index serve` and `blind-index token` run blind indexes
  for `decision_ref` and `subject_ref`, and `owner sign-blind-index` signs the
  vault's blind-index setting.

### Manage the vault

- `hold set` and `hold clear` place and lift a legal hold on one object or the whole
  vault.
- `delete` deletes an object, and `subject erase` deletes every object of one
  subject. Neither deletes an object under a legal hold or WORM retention: `delete`
  refuses it, and `subject erase` lists it.

### Auditors, delegations and escrow

- `auditor keygen` creates an auditor's keys. An auditor works with `--delegation`
  and `--auditor-key` in place of a credential.
- `delegation root`, `create`, `attenuate`, `inspect`, `list` and `revoke` manage
  auditor delegations. `grant` gives an auditor the opening secret of one object.
- `escrow config create`, `set` and `show` manage threshold escrow,
  `escrow custodian-key` prints Octet's custodian key, `escrow release` releases a
  custodian's share offline, and `escrow request` asks Octet's custodian for its
  share. `open --escrow` opens an object with the released shares.
- `escrow config create` writes version 2 configurations by default. A version 2
  configuration binds the owner key that signs it, from a key file or a YubiKey PIV
  slot, so Octet's custodian checks every request for its share against your own
  signatures: the owner key, its signed replacements, your delegation root and the
  auditor's delegation. `escrow config set` refuses a configuration whose owner key
  is no longer the vault's current one, before sending it. `--config-version 1`
  still writes an unbound version 1 configuration, for a vault that does not accept
  version 2 yet. `escrow config show` prints each configuration's version and owner
  key.
- `open --escrow --root-key` requests Octet's share itself when it is the one share
  missing. It registers a short-lived delegation for that one object (15 minutes by
  default, `--delegation-minutes`, at most 60), requests the share, revokes the
  delegation whatever the answer, and opens the object. `--release-out` keeps
  Octet's release for `verify --escrow`, and `--allow-list` records the events the
  request causes. With every share given, it requests nothing. More than one share
  short, it stops before registering anything.

### Monitor

- `monitor` checks log consistency, owner signatures and witness cosignatures
  (`--witness`, `--min-cosignatures`) since its last run, and raises an ALERT for any
  key, policy or delegation event that is not on your allow-list.
  `--retention-sample N` challenges N random objects per run. `--notify-webhook`
  posts a JSON summary, signed with `--notify-secret-file`, and `--notify-always`
  posts after a clean run too.
- `monitor` checks the certificate of every delegation root set since its last run:
  the vault must serve it, it must be the certificate the log commits to, and the
  owner key that was current at that point in the log must have signed it. A root
  certified by an owner key that had already been replaced raises the ALERT
  `delegation_root_retired_owner`, which no allow-list line silences. Treat that
  owner key as stolen and report the alert to Octet.
- An allow-list line `<event_type> <subject>` allows every event of that type and
  subject. A line `<event_type> <subject> <log index>` allows only the event at that
  index. `open --escrow --root-key --allow-list` writes its escrow lines with their
  index, so they allow that request and release only.
- Each `policy_changed` line says who made the change: `Octet operator`, or
  `customer, portal` with the portal action and terms version. A change that is not
  on your allow-list is an ALERT whoever made it.

### Options

- `--deployment prod` is the default. `--base-url` and `--log-origin` override the
  API host and the log origin. A flag always beats its environment variable
  (`OCTET_VAULT_DEPLOYMENT`, `OCTET_VAULT_URL`, `OCTET_VAULT_LOG_ORIGIN`), and a flag
  and a variable that disagree are refused before any request, naming both
  (exit 64).
- Every command uses the same exit status: 0 VALID, 1 INVALID (a check failed), 2
  ALERT, 3 INCONCLUSIVE, 4 could not run (a credential, the network, a key file, a
  wrong key or passphrase, a server error, or input that cannot be read), and 64 a
  usage error.
- `--json` prints JSON instead of text. A report (`verify`, `verify-log`,
  `verify-renewal`, `retention-challenge`, `monitor`, `export`) starts with
  `format`, `result`, `exit_code` and `verdict`, and its check names are unique.
  `export --json` lists the files it wrote. Under `--json` an error is a JSON object
  on stderr. `schema/report-1.schema.json` is the JSON Schema.
- `delete`, `subject erase` and `key revoke` need `--yes`. On a terminal they ask you
  to type the object, `erase` or the key to confirm; otherwise they exit 64.
- `completions <shell>` prints a shell completion script for bash, zsh, fish,
  PowerShell or Elvish.
- `--help` groups the commands (Setup, Objects, Verify, Admin, Auditors) and lists
  the options every command takes under "Global options". Every flag and argument
  has a description.
- `-V` prints the version. `--version` also prints the commit, the target, the build
  date and the IDs of the pinned roots.
- `--token-file` can come from `OCTET_VAULT_TOKEN_FILE`. A token is checked before
  it is sent: an empty one, one that is not a `vaults:read` or `vaults:admin` token,
  or an expired one is refused, naming the file or variable it came from.
- Errors say what to do. A 401 adds "Mint a new vaults:read token in the portal", a
  403 for a missing scope "This needs a vaults:admin token". An HTTP error reads
  `HTTP <status> <code>: <detail>`. A host the CLI cannot reach is named with the
  cause: connection refused, DNS, TLS or a timeout.
- A passphrase prompt without a terminal names the flag and the variable to use
  instead.
- `key list` prints the vault's recipient keys with kid, fingerprint, status,
  registration time and owner signature. `key info <file>` prints a key file's
  fingerprint and, with a token, its kid. Opening an object with the wrong key names
  both kids and both fingerprints.
- `open` prints a summary of the object (type, platform, kid, times, proof size).
  `--json` prints the whole evidence bundle, as before.
- `list` prints a header and a `TYPE` column, and checks `--since` and `--until` as
  RFC 3339 times before any request.
- Slow commands (`list --all`, `export`, `monitor`, `verify-renewal --leaves`) show a
  progress counter on stderr when it is a terminal.
- Requests carry the User-Agent `octet-vault/<version>`.

### Changed

These flags and variables have new names. The old ones still work for now and print
a one-line note on stderr naming the new one.

| Command | Old name | New name |
|---|---|---|
| Commands that take `--key`, and `keygen` | `--passphrase-file` | `--key-passphrase-file` |
| `owner keygen` | `--passphrase-file` | `--owner-passphrase-file` |
| `auditor keygen` | `--passphrase-file` | `--auditor-passphrase-file` |
| `delegation root keygen`, `delegation create` | `--passphrase-file` | `--root-passphrase-file` |
| Commands that take `--key`, and `keygen` | `OCTET_VAULT_PASSPHRASE` | `OCTET_VAULT_KEY_PASSPHRASE` |
| `owner keygen` | `OCTET_VAULT_PASSPHRASE` | `OCTET_VAULT_OWNER_PASSPHRASE` |
| `auditor keygen` | `OCTET_VAULT_PASSPHRASE` | `OCTET_VAULT_AUDITOR_PASSPHRASE` |
| `delegation root keygen`, `delegation create` | `OCTET_VAULT_PASSPHRASE` | `OCTET_VAULT_ROOT_PASSPHRASE` |
| `owner replace` | `--current` | `--current-owner-key` |
| `owner replace` | `--current-passphrase-file` | `--current-owner-passphrase-file` |
| `owner replace` | `--current-piv` | `--current-owner-piv` |
| `owner replace` | `--new` | `--new-owner-key` |
| `owner replace` | `--new-piv` | `--new-owner-piv` |
| `subject erase` | `--token` | `--subject-ref-token` |
| `blind-index serve` | `--key` | `--blind-index-key` |
| `blind-index serve` | `--secret-file` | `--blind-index-secret-file` |
| `recovery transfer` | `--to` | `--restorer-key` |
| `escrow release` | `--requester` | `--requester-key` |
| `list`, `fetch`, `open`, `export`, `verify`, `verify-log`, `recompute`, `escrow request` | `--delegation`, `--auditor-key`, `--auditor-passphrase-file`, `--grant`, `--escrow` before the command name | the same options after the command name |

- `--ykman` (and `OCTET_VAULT_YKMAN`) names the yubikey-manager executable for FIDO2
  security keys too, not only for YubiKey PIV slots.
- `fetch` and `export` refuse an output directory that has files in it, unless
  `--force`.
- `monitor --allow-list` with a file that does not exist is an error. Before, it read
  as an empty allow-list. Create an empty file to allow nothing.
- An `http://` base URL or blind-index evaluator is refused unless it is a loopback
  address, so a token never crosses the network in cleartext. A redirect is never
  followed: it is reported with its target.
- An error that stops a command exits 4. Before, it exited 1, which is now only a
  failed check. A usage error exits 64.
- A stale `OCTET_VAULT_DEPLOYMENT` no longer stops a command that makes no request,
  such as `keygen`. It prints a warning instead.

### Upgrading from 0.3

- Errors exit 4, not 1, so 1 always means a failed check. A `monitor` notification
  that could not be sent exits 4 after a clean run.
- `verify --json`: `verdict` is the overall result, and the proof's own verdict is
  `proof_verdict`. Before, `verdict` was the proof's own and could read VALID while
  a log check failed.
- `verify` without your app's identity is INCONCLUSIVE (exit 3). Add
  `--android-app-identity`, or `--app-attest-team-id` and `--app-attest-bundle-id`,
  or `--any-app`.
- An allow-list line's third field must be a decimal log index, and a line with a
  fourth field is an error that names the file and the line. `monitor` stops before
  any request. Before, extra fields were ignored.
