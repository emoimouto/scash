# Scash Core 2.3.1 ("Mid-World" / Bitcoin Core 30.4) Release Notes

Scash Core 2.3.1 builds on Bitcoin Core 30.4 while preserving backward compatibility for existing Scash users, miners, and pools. This release focuses on automatic out-of-the-box peer discovery, 10x lower default fees, portable Linux builds, and retaining legacy wallet support that upstream Bitcoin Core 30.x removed.

## Key Changes

### Out-of-the-Box Peer Discovery
- **Refreshed Live Fixed Seeds (`src/chainparamsseeds.h`)**: Replaced dead legacy seed IPs with live, verified Scash mainnet nodes on port `8343` (including `magicalgirlsunite.moe` when reachable), so fresh nodes connect and sync without manually configuring `addnode` IPs.
- **Stale `peers.dat` Fallback Fix (`src/net.cpp`)**: Fixed an issue on upgraded installations where an outdated `peers.dat` prevented fixed seeds from loading (`Added 0 fixed seeds from reachable networks`). Fixed seeds are now automatically injected after 60 seconds whenever `addrman` has zero tried/verified IPv4 peers (`addrman.Size(NET_IPV4, true) == 0`).

### Legacy Wallet & RPC Compatibility
- **Legacy Wallet Creation Preserved**: Upstream Bitcoin Core 30.x removed the ability to create legacy-format wallets in favor of descriptor-only wallets. Because many existing Scash users, scripts, and mining setups still rely on traditional wallet workflows, Scash Core 2.3.1 intentionally retains the ability to create and use legacy-type wallets alongside modern descriptor wallets—giving everyone a smooth transition path instead of a forced break.
- **Wallet RPC Backward Compatibility**: Restored the legacy top-level `balance`, `unconfirmed_balance`, and `immature_balance` fields in `getwalletinfo`, and kept `settxfee` enabled so existing pools, payout scripts, and RPC tools continue working without changes.

### Fees & Mempool Policy
- **10x Lower Minimum Transaction Fees (`0.00000100 SCASH/kvB`)**: Lowered `DEFAULT_MIN_RELAY_TX_FEE`, `DEFAULT_TRANSACTION_MINFEE`, and `DEFAULT_FALLBACK_FEE` to `100 sat/kvB` (`0.1 sat/vB`), and automatically migrates cached `0.00001000` custom fee settings in `QSettings`.
- **Anti-Spam Default**: Keeps `DEFAULT_ACCEPT_DATACARRIER = false`.

### Security, GUI & Packaging
- **Bitcoin Core 30.4 Security & Qt 6 Upgrade**: Incorporates all upstream Bitcoin Core 30.0–30.4 security and stability fixes along with native Qt 6 Dark/Light OS theming.
- **Pure `scash-qt` + Optional `scash-qtkawaii`**: Base `scash-qt` stays 100% pure; an optional `scash-qtkawaii` binary with a 2K QHD dark-muted theme is bundled in the release folder alongside `scashd` and `scash-qt`.
- **Portable Linux x86_64 Builds (`glibc 2.35+`)**: Linux release binaries are compiled in an Ubuntu 22.04 LTS environment so they run cleanly on Debian 12, Ubuntu 22.04/24.04, and other modern Linux distributions.

## Building from Source
Users are advised to build from source. See [`doc/build-scash.md`](../../build-scash.md) for full CMake build instructions for Linux and Windows cross-compilation.
