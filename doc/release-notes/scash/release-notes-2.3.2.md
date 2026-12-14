# Scash Core 2.3.2 ("Mid-World" / Bitcoin Core 30.4) Release Notes

Scash Core 2.3.2 is a performance, security, and build-hygiene update to Scash 2.3.1. Consensus rules and the RandomX proof-of-work algorithm remain 100% unchanged.

## Key Changes

### Security & DoS Protection
- **Orphan `inv` Announcement DoS Fix (`CVE-2026-117348`, `src/net_processing.cpp`)**: Backports Bitcoin Core 30.5 (PR `#35878`) to deduplicate repeated tx announcements inside a single `inv` message, preventing peers from stalling block/tx processing via repeated orphan wtxids.
- **Mainnet `nMinimumChainWork` (`src/kernel/chainparams.cpp`)**: Anchored at block `157000`, enabling Bitcoin Core's anti-DoS headers pre-sync protection against low-work fake chains.

### Faster IBD & Accurate Sync Progress
- **Parallel RandomX Header Verification (`src/pow.cpp`, `src/validation.cpp`)**: Pre-verifies unknown header batches across up to 8 cores (or 40% of threads, up to 64, on high-core-count CPUs) outside `cs_main` using a shared read-only `randomx_cache` and lightweight per-thread VMs, dramatically speeding up fresh IBD and preventing peer timeouts.
  - **1-Core / Low-RAM Safe**: Automatically falls back to the single-threaded path on 1-core devices (e.g., Raspberry Pi) or `-par=1` with zero extra threads or RAM.
  - **Anti-DoS Safeguards**: Skips already-known headers, rejects invalid `nBits`/commitments before touching RandomX, and falls back to sequential verification if a batch spans > 4 epochs.
- **Mainnet `chainTxData` (`src/kernel/chainparams.cpp`)**: Populated from mainnet height `157862`, fixing the `"Progress: 100.00% / Estimated time left: Unknown"` UI quirk during IBD.

### Build Hygiene & Packaging
- **Self-Contained C++ LRU Cache (`src/pow.cpp`)**: Replaces `boost/compute/detail/lru_cache.hpp` so building from source with `make -C depends` works out of the box.
- **Portable Linux x86_64 Builds (`glibc 2.35+`)**: Built in Ubuntu 22.04 LTS for Debian 12, Ubuntu 22.04/24.04, and other modern distros.

## Building from Source
Users are advised to build from source. See [`doc/build-scash.md`](../../build-scash.md) for CMake build instructions.
