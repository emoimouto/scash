# Scash Core 2.3.1 ("Mid-World" / Bitcoin Core 30.4) Pre-release Notes

Scash Core 2.3.1 is a maintenance update to Scash 2.3.0 focused on out-of-the-box peer discovery so users never have to manually configure `addnode` IPs.

## Highlights
- **Refreshed Live Fixed Seeds (`src/chainparamsseeds.h`)**: Replaces dead legacy seed IPs with live, verified Scash mainnet nodes on port `8343` (including `magicalgirlsunite.moe` when reachable).
- **Stale `peers.dat` Fallback Fix (`src/net.cpp`)**: Ensures `vFixedSeeds` are automatically injected after 60 seconds whenever `addrman` has zero tried/verified IPv4 peers (`addrman.Size(NET_IPV4, true) == 0`), fixing `Added 0 fixed seeds from reachable networks` on upgraded installations.
- **Bitcoin Core 30.4 Security & Qt 6 Upgrade**: Incorporates all Bitcoin Core 30.0–30.4 security fixes and native Qt 6 Dark/Light OS theming.
- **10x Lower Minimum Transaction Fees (`0.00000100 SCASH/kvB`)**: Lowers `DEFAULT_MIN_RELAY_TX_FEE`, `DEFAULT_TRANSACTION_MINFEE`, and `DEFAULT_FALLBACK_FEE` to `100 sat/kvB` (`0.1 sat/vB`) and automatically migrates cached `0.00001000` custom fee settings in `QSettings`.
- **Anti-Spam & Wallet RPC Compatibility**: Keeps `DEFAULT_ACCEPT_DATACARRIER = false`, restores legacy `balance`/`unconfirmed_balance`/`immature_balance` fields in `getwalletinfo`, and keeps `settxfee` enabled.
- **Pure `scash-qt` + Low-Key Side Wallet**: Base `scash-qt` stays 100% pure; an optional `scash-qtkawaii` binary with a 2K QHD dark-muted theme is bundled inside the release folder alongside `scashd` and `scash-qt`.
