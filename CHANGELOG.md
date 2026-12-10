# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.1] - 2026-12-10

Adds source verification to `hatchway deploy` and adapts `hatchway forge` to forge 1.10.

### Added

- `hatchway deploy --verify` publishes the contract's source once the deployment is confirmed,
  through `forge verify-contract` (Sourcify by default; `--verifier` and `--verifier-url` for
  Etherscan, Blockscout and others, with keys from forge's usual environment variables or
  `foundry.toml`). A failed verification leaves the deployment in place, exits with the new
  code 11 (`VERIFICATION_FAILED`) and prints the command to retry.
- `hatchway deploy --rpc-url` accepts `foundry.toml` `rpc_endpoints` aliases in Foundry projects,
  as `hatchway forge` does.
- A guide to verifying contracts with `deploy`, `forge … --verify` and Hardhat.

### Changed

- With forge 1.10 and later, `hatchway forge … --broadcast` checks before opening the signing
  page whether forge will refuse the run because the script's previous broadcast is unfinished
  (for example after a rejection or Ctrl+C), instead of failing after the wallet has connected,
  and points to `--start-fresh`. `--resume` is refused with those versions: forge resumes
  through the endpoint the earlier run saved, which was that run's closed session.
- Dependencies: `viem` 2.58.1 and `open` 11.0.4; the signing page is built with Preact 11.2.

### Security

- `ws` 8.21.0, installed with viem, has advisory GHSA-37g9-w4hg-h9qr (memory exhaustion over a
  WebSocket connection). Hatchway never opens a WebSocket, as its RPC client is HTTP(S) only, so
  it is not exposed; the audit ignores the advisory until viem moves to `ws` 8.23.0 or later.

## [0.1.0] - 2026-11-01

First release, published to npm by hand (no `v0.1.0` tag or GitHub release).

### Added

- `hatchway forge`: runs `forge script` with a browser wallet as the sender via
  `--unlocked --sender --slow` and a loopback JSON-RPC bridge. Resolves `foundry.toml` RPC
  aliases, refuses conflicting signer flags, absorbs forge's request retries.
- `hatchway hardhat` and the `hatchway/hardhat` plugin for Hardhat 3: ethers/viem scripts,
  message and typed-data signatures, Hardhat Ignition.
- `hatchway deploy` for single compiled contracts with typed constructor arguments and value.
- `hatchway connect`: a wallet-backed local RPC endpoint for cast, viem, ethers and others.
- `hatchway doctor` and `hatchway chains`.
- Local signing page: EIP-6963 wallet discovery, decoded review (contract names, constructor
  and call arguments, CREATE/CREATE2 address prediction), simulation, fee estimates, warnings,
  network switching, account-change handling, reload recovery, light and dark themes.
  `bytes1`–`bytes32` arguments that hold text, such as `bytes32("token")`, show that text next
  to the hex (and as `text` in `--json` events).
- Approval engine: nonce-ordered, one request at a time after the previous is mined;
  post-broadcast integrity verification; replacement detection; recovery of transactions sent
  while the page was reloading; abandonment and timeouts.
- Security: loopback-only server, DNS-rebinding and CSRF protection, one-time pairing via URL
  fragment, strict CSP, secret redaction.
- `--json` NDJSON events and meaningful exit codes; run records in `.hatchway/runs/`.
- Unit, security, integration (forge, Hardhat, anvil, packed tarball) and Playwright tests;
  CI for Linux, macOS and Windows; release workflow with npm trusted publishing.

### Security

Hardening from an independent review before release (details in
`docs/research/security-considerations.md`):

- Transaction hashes are released only after the broadcast is verified; fabricated, reused or
  older-transaction hashes are rejected; contents are re-checked when a late transaction appears.
- Only read RPC methods are forwarded; every send/sign variant is refused, including from
  Hardhat scripts signing with a local key.
- Session links are single-use, with an authenticated handoff link for another browser.
- The bridge URL is passed to forge through its environment, not its arguments; run records and
  terminal output are scrubbed of credentials and terminal escape sequences.
- A wallet broadcast after a withdrawn request is detected and stops the run.

[Unreleased]: https://github.com/successaje/hatchway/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/successaje/hatchway/releases/tag/v0.1.1
[0.1.0]: https://github.com/successaje/hatchway/releases/tag/v0.1.0
