# Building Scash Core (CMake — v2.2.0 / v2.3.0 / v2.3.1+)

Scash Core v2.2.0+ (Bitcoin Core 29.x / 30.x) uses **CMake** instead of Autotools.

## 1. Install Build Dependencies (Ubuntu 22.04 / 24.04 / Debian 12+)

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential libtool autotools-dev automake pkg-config bsdmainutils \
  python3 curl git cmake ninja-build bison flex gperf xz-utils libxcb-xinerama0-dev
```

## 2. Build `depends` (Includes RandomX & Qt 6)

```bash
make -C depends HOST=x86_64-pc-linux-gnu NO_ZMQ=1 NO_USDT=1 NO_IPC=1 -j$(nproc)
```

## 3. Configure & Compile with CMake

```bash
cmake -B build --toolchain depends/x86_64-pc-linux-gnu/toolchain.cmake \
  -DCMAKE_PREFIX_PATH="$PWD/depends/x86_64-pc-linux-gnu" \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_GUI=ON -DENABLE_WALLET=ON -DBUILD_TESTS=ON \
  -DWITH_ZMQ=OFF -DENABLE_IPC=OFF -DWITH_USDT=OFF

cmake --build build -j$(nproc)
```

## 4. Run Unit Tests

```bash
./build/bin/test_scash --run_test=arith_uint256_tests,uint256_tests,pow_tests,rpc_tests,script_tests
```

## 5. Cross-Compiling for Windows (64-bit)

```bash
sudo apt-get install -y g++-mingw-w64-x86-64-posix nsis zip
sudo update-alternatives --set x86_64-w64-mingw32-gcc /usr/bin/x86_64-w64-mingw32-gcc-posix
sudo update-alternatives --set x86_64-w64-mingw32-g++ /usr/bin/x86_64-w64-mingw32-g++-posix

make -C depends HOST=x86_64-w64-mingw32 NO_ZMQ=1 NO_USDT=1 NO_IPC=1 -j$(nproc)
cmake -B build-win --toolchain depends/x86_64-w64-mingw32/toolchain.cmake \
  -DCMAKE_PREFIX_PATH="$PWD/depends/x86_64-w64-mingw32" \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_GUI=ON -DENABLE_WALLET=ON -DBUILD_TESTS=ON -DBUILD_GUI_TESTS=OFF \
  -DWITH_ZMQ=OFF -DENABLE_IPC=OFF -DWITH_USDT=OFF
cmake --build build-win -j$(nproc)
```
