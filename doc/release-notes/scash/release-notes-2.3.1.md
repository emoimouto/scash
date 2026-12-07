# Scash Core 2.3.1 ("Mid-World" / Bitcoin Core 30.4) Pre-release Notes

Scash Core 2.3.1 is a maintenance update to Scash 2.3.0 focused on out-of-the-box peer discovery so users never have to manually configure `addnode` IPs.

## Highlights
- **Refreshed Live Fixed Seeds (`src/chainparamsseeds.h`)**: Replaces dead legacy seed IPs with live, verified Scash mainnet nodes on port `8343` (including `magicalgirlsunite.moe` when reachable).
- **Stale `peers.dat` Fallback Fix (`src/net.cpp`)**: Ensures `vFixedSeeds` are automatically injected after 60 seconds whenever `addrman` has zero tried/verified IPv4 peers (`addrman.Size(NET_IPV4, true) == 0`), fixing `Added 0 fixed seeds from reachable networks` on upgraded installations.
