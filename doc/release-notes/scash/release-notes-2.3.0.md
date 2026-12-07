# Scash Core 2.3.0 ("Mid-World" / Bitcoin Core 30.4) Release Notes

Scash Core 2.3.0 upgrades the Scash node and Qt 6 GUI wallet from Bitcoin Core 29.3 to **Bitcoin Core 30.4** with 10x lower minimum transaction fees and full consensus compatibility with the existing Scash network (RandomX v1.2.1 — no hard fork).

## Highlights
- **Bitcoin Core 30.4 Security & Qt 6 Upgrade**: Incorporates all Bitcoin Core 30.0–30.4 security fixes and native Qt 6 Dark/Light OS theming.
- **10x Lower Minimum Transaction Fees (`0.00000100 SCASH/kvB`)**: Lowers `DEFAULT_MIN_RELAY_TX_FEE`, `DEFAULT_TRANSACTION_MINFEE`, and `DEFAULT_FALLBACK_FEE` to `100 sat/kvB` (`0.1 sat/vB`) and automatically migrates cached `0.00001000` custom fee settings in `QSettings`.
- **Anti-Spam & Wallet RPC Compatibility**: Keeps `DEFAULT_ACCEPT_DATACARRIER = false`, restores legacy `balance`/`unconfirmed_balance`/`immature_balance` fields in `getwalletinfo`, and keeps `settxfee` enabled.
- **Pure `scash-qt` + Low-Key Side Wallet**: Base `scash-qt` stays 100% pure; an optional `scash-qtkawaii` binary with a 2K QHD dark-muted theme is bundled inside the release folder alongside `scashd` and `scash-qt`.
