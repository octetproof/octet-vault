# Security

## Reporting a vulnerability

Report a suspected vulnerability privately to **security@octetproof.com**. That
includes a sealed object that opens or verifies when it should not, a verification
that passes for a tampered log, receipt or checkpoint, and any key-handling flaw in
the CLI, the monitor action or the monitor image. Include the `octet-vault --version`
output, the exact command, and the smallest evidence directory that shows the
problem. Do not open a public issue for a verification bypass until it has been
triaged.

## What the release signature covers

The `cosign` check in the README confirms that `SHA256SUMS` was signed by this
repository's `sign-release.yml` workflow for exactly that release tag. The `shasum`
check then confirms the binary is the one listed in that signed file. The monitor
image is signed by digest by the same workflow, and its digest is listed in the same
file (`octet-vault-image.txt`).

The binaries and the image are not reproducible builds. The signature and the
checksum are how you check them.

## What `verify` establishes

What each check line means, and what a passing `verify` or `monitor` run does and
does not establish, is documented at
[octetproof.com/docs/vaults](https://octetproof.com/docs/vaults/) (Reference, Check
lines and exit codes). A NOT-CHECKED or ABSENT line is not a pass.
