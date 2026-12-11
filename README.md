Scash Core integration/staging tree
===================================

https://scashnetwork.org

> **Forked from:** [scashnetwork/scash](https://github.com/scashnetwork/scash) (upstream: [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin))

What is Scash Core?
-------------------

Scash Core connects to the Scash peer-to-peer network to download and fully
validate blocks and transactions. It also includes a wallet and graphical user
interface (`scash-qt`), which can be optionally built.

Scash Core is a RandomX CPU-mineable Proof-of-Work continuation of Bitcoin Core
(currently rebased on **Bitcoin Core v30.4** with ASERT per-block difficulty
adjustment, first-seen mempool policy, and anti-spam defaults).

Further information about Scash Core is available in the [doc folder](/doc),
including:

- [CMake Build Guide (`doc/build-scash.md`)](/doc/build-scash.md)
- [Scash Release Notes (`doc/release-notes/scash/`)](/doc/release-notes/scash)

License
-------

Scash Core is released under the terms of the MIT license. See [COPYING](COPYING)
for more information or see https://opensource.org/licenses/MIT.

Development Process
-------------------

The `scash_master` branch tracks the latest stable Scash Core release series,
while versioned release branches (`scash-28.4-narnia`, `scash-29.3-fillory`,
`scash-30.4-Mid-World`) preserve each major Bitcoin Core rebase milestone.
Releases are tagged using the format `scash_v<major>.<minor>.<patch>-<codename>-core-<core_version>`.

Testing
-------

Testing and code review is the bottleneck for development; we get more pull
requests than we can review and test on short notice. Please be patient and help
out by testing other people's pull requests, and remember this is a security-critical
project where any mistake might cost people lots of money.

### Automated Testing

Developers are strongly encouraged to write [unit tests](src/test/README.md) for new code,
and to submit new unit tests for old code. Unit tests can be compiled and run with CMake:

```bash
cmake -B build -DBUILD_TESTS=ON
cmake --build build -j$(nproc)
ctest --test-dir build --output-on-failure
./build/bin/test_scash --run_test=arith_uint256_tests,uint256_tests,pow_tests,rpc_tests,script_tests
```

There are also [regression and integration tests](/test), written in Python.
To run them:

```bash
build/test/functional/test_runner.py
```

### Manual Quality Assurance (QA) Testing

Changes should be tested by somebody other than the developer who wrote the
code. This is especially important for large or high-risk changes.

Translations
------------

Translations are inherited from upstream Bitcoin Core and compiled via Qt's
`lrelease` toolchain when building `scash-qt`.
