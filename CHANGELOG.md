# Changelog

This file records user-visible and operator-visible CC-WALLET releases. Detailed,
copy-ready Forgejo release texts are stored in `release-notes/`.

## [1.2.0] - 2026-12-06

### Added

- Complete indices 0 through 50 are scanned for every coin after mnemonic-only
  recovery, with recovery retained until state and history checkpoints agree.
- A hidden `rescanWalletCoin(coin, apply)` support function audits and, when
  explicitly requested, repairs older recovered wallets.
- Expanded history CSV export includes transaction identifiers, output indices,
  addresses, confirmation data and zero-sum balance/fee reconciliation rows.
- The calculator provides inline arithmetic controls on touch and desktop input,
  plus an optional origin-local cash-back percentage action.
- `proxyInfo` reports the canonical proxy `sourceId`; ROT registrations can retain
  a bounded `rotVersion` when supplied.
- Unknown proxy candidates are admitted only after one bounded public
  `proxyInfo` verification; final approval remains an operator decision.

### Changed

- Startup uses a short splash and waits for resolved local PIN configuration
  before deciding whether a password dialog is required.
- ROT registration failures distinguish identity/IP conflicts, capacity limits
  and per-IP limits while retaining the existing HTTP and cooldown contracts.
- Browser source and release checksums are generated from clean UTF-8 files.

### Compatibility

- Wallet storage, proxy protocol 1 and existing ROT registrations remain
  compatible.
- ROTs that do not send `rotVersion` remain supported.

## [1.1.0] - 2026-10-05

### Added

- PAK became a normal operational, legacy-only wallet coin after its complete
  acceptance gate.
- CDN outgoing payments gained native P2WPKH destination support while
  wallet-owned addresses remained legacy.
- Portuguese and Russian interface packages joined the selectable language set.

### Changed

- AUR remained legacy-only because its SegWit deployment was not active.
- DEM retained six-decimal amounts and its timestamped transaction format.
- The proxy accepted complete validated coin coverage from approved peers and
  gained the PAK protocol definition and chain anchor.

### Known packaging issue

- The committed `SHA256SUMS.txt` contains a stale `rooty.js` checksum. The tag is
  retained unchanged; this is a manifest error, not a different release payload.

## [1.0.0] - 2026-09-20

### Added

- First tagged production baseline of the non-custodial browser wallet.
- Local mnemonic lifecycle, deterministic legacy address derivation, local
  transaction construction/signing and proxy-backed state/history access.
- Bounded proxy discovery and failover, PIN protection, balance privacy,
  multilingual interface packages and a locally bundled browser dependency set.
- Initial end-to-end EFL wallet slice and the multicoin acceptance framework.

### Boundaries

- Address discovery was bounded at index 50.
- Wallet-owned addresses used the deliberate legacy P2PKH compatibility model.
- No service worker was included; explicit asset query versions controlled cache
  refreshes.
