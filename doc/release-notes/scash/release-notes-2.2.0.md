# Scash Core 2.2.0 ("Fillory" / Bitcoin Core 29.3) Release Notes

Scash Core 2.2.0 upgrades the Scash node and GUI wallet from Bitcoin Core 28.4 to **Bitcoin Core 29.3** and migrates the build system from Autotools to **CMake** (C++20).

## Highlights
- **Bitcoin Core 29.3 & CMake Migration**: Full CMake/C++20 build pipeline with `depends` RandomX static linking and updated `doc/build-scash.md`.
- **RandomX & ASERT Consensus Hardening**: Restores all Scash validation hunks (two-stage `AcceptBlockHeader` RandomX commitment verification, `LoadBlockIndexGuts` & `ReadBlockFromDisk` checks, `-suspiciousreorgdepth`, and BIP94/2016-block retarget guards for ASERT).
- **Windows Qt GUI Fix**: Fixes `DummyAddress` in `src/qt/guiutil.cpp` for `SCASHMAIN`, `SCASHTESTNET`, and `SCASHREGTEST` so `scash-qt.exe` loads descriptor wallets cleanly without assertion crashes.
- **Mining & RPC Compatibility**: Preserves `rx_epoch`, `rx_hash`, `rx_cm`, `"pow_algo": "randomx"`, `"rx_epoch_duration"`, and legacy string `warnings` compatibility for `cpuminer-scash` and pools.
