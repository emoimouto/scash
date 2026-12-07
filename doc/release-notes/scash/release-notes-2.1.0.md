# Scash Core 2.1.0 ("Narnia" / Bitcoin Core 28.4) Release Notes

Scash Core 2.1.0 upgrades the Scash node and GUI wallet from Bitcoin Core 27.0 to **Bitcoin Core 28.4** while preserving full consensus compatibility with the Scash RandomX mainnet.

## Highlights
- **Bitcoin Core 28.4 Rebase**: Brings all upstream Bitcoin Core 28.0–28.4 P2P, validation, wallet, and security improvements.
- **RandomX PoW & ASERT Preserved**: Full RandomX v1.2.1 (`RandomX-Scash\x01`) verification and `aserti3-2d` per-block difficulty adjustment unchanged (no hard fork).
- **Scash Community Policy Defaults**: First-seen mempool policy (No-RBF), anti-spam `DEFAULT_ACCEPT_DATACARRIER = false`, Ordinals dead-code filter (`SCRIPT_VERIFY_DISCOURAGE_ORDINALS`), and XOR-obfuscated block files (`-blocksxor=1`).
- **Build & Test Fixes**: C++20 `<cstdint>` compatibility patch in `depends/packages/randomx.mk` and 79/79 passing unit tests.
