# Ferrier

Ferrier is an iPhone terminal for driving long-running work and coding agents on your own Mac, Linux machine, or VPS.
Your code, shell credentials, and agent subscriptions stay on your host.

## What is `ferrier-hook`?

`ferrier-hook` is the host-side daemon and command-line tool that normalizes events from supported coding agents for Ferrier.
The Ferrier iOS app connects to your host over SSH or Mosh for terminal access.
`ferrier-hook` runs separately on that host and provides the host integration used by Ferrier's agent event, notification, and approval flows.
It does not run on your iPhone and does not proxy your terminal session.

## Release status

No public `ferrier-hook` release is available yet.
Use the commands below only after this repository publishes its first signed release.

## Install

### Homebrew on macOS

Homebrew is the recommended installation method on macOS.

```sh
brew tap FerrierHQ/ferrier-app https://github.com/FerrierHQ/ferrier-app
brew install FerrierHQ/ferrier-app/ferrier-hook
```

The Formula installs the `ferrier-hook` package only.
It does not pair your host, change coding-agent configuration, or install and start the user service.

### Manual install on macOS or Linux

Use the manual installer on Linux, or on macOS when Homebrew is unavailable.

```sh
curl -fsSL https://raw.githubusercontent.com/FerrierHQ/ferrier-app/main/install.sh | sh
```

The installer downloads and verifies the package, installs it, and prints the next steps.
It does not automatically run `ferrier-hook install all`.
Package installation, pairing, coding-agent integration, and service setup are separate operations.
Follow the commands printed by the installer to complete only the integrations you want.

## Release assets and verification

A valid versioned release contains these assets:

- `ferrier-hook_X.Y.Z_darwin_arm64.tar.gz`
- `ferrier-hook_X.Y.Z_darwin_amd64.tar.gz`
- `ferrier-hook_X.Y.Z_linux_arm64.tar.gz`
- `ferrier-hook_X.Y.Z_linux_amd64.tar.gz`
- `checksums.txt`
- A signed `release-manifest.json` and its detached signature
- An SPDX JSON SBOM
- In-toto provenance

The signed release manifest is the machine-readable source of truth for asset names, sizes, SHA-256 digests, source commit, build identity, compatibility, and rollback policy.
The installer and updater verify the manifest signature and the selected archive's SHA-256 digest before changing the installed package.
Verification fails closed if the manifest, detached signature, matching asset entry, SHA-256 tool, or supported signature verifier is unavailable.
The release signature uses Ed25519 with `ssh-keygen -Y verify` and the namespace `ferrier-hook-release-v1`.

The release signing key has not been generated.
The following values are explicit placeholders and are not trust anchors:

- Public key: `__FERRIER_RELEASE_PUBLIC_KEY_NOT_GENERATED__`
- SHA-256 fingerprint: `__FERRIER_RELEASE_KEY_FINGERPRINT_NOT_GENERATED__`

The public key will be published at `keys/ferrier-hook-release.pub` and mirrored by Ferrier's other trust surfaces before the first release.
Do not trust a release while either placeholder remains in this README.

Ferrier's detached release signature verifies the downloaded bytes against Ferrier's release key.
It is not Apple notarization and does not claim that Apple has verified the publisher or scanned the binary.
Until a release explicitly states that its Darwin binary is notarized, macOS may require approval through System Settings → Privacy & Security after the first launch attempt.
Do not disable Gatekeeper globally.

## Report an issue

Use the repository's [issue chooser](https://github.com/FerrierHQ/ferrier-app/issues/new/choose) for bug reports and feature requests.
For bugs, include your host operating system and architecture, installation method, `ferrier-hook` version, steps to reproduce, and redacted `ferrier-hook doctor` output when available.
Never include access tokens, pairing URLs, private keys, credentials, or other secrets in an issue.
