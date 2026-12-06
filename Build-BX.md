Bitcoin Explorer provides a simple installer for building from sources on **Linux** and **OSX** as well as Visual Studio projects for **Windows**. Sources can also be built manually using Autotools. **Windows** and 64-bit **ARM Linux** executables can also be cross-compiled on Linux, see [below](#self-contained-builds-cross-compilation-and-deployment).

Please see build instructions in the [README](https://github.com/enVinci/libbitcoin-explorer/blob/version3/README.md) file, in particular:

* [Building with All Features](https://github.com/enVinci/libbitcoin-explorer/blob/version3/README.md#building-with-all-features) (ICU, BIP-38/39/85, CurveZMQ):
  `./install-cmake.sh --with-icu --build-icu --build-boost --build-zmq --disable-shared --prefix=/usr/local/bx`
* [Building Local Changes on Linux](https://github.com/enVinci/libbitcoin-explorer/blob/version3/README.md#building-local-changes-on-linux): add `--local-repos=<path>` to build local checkouts (e.g. `$HOME/Downloads/libbitcoin-system`) instead of cloning them from GitHub, or rebuild only the changed projects with cmake.

### Self-contained builds, cross-compilation and deployment

The [`build-bx.sh`](https://github.com/enVinci/libbitcoin-explorer/blob/version3/build-bx.sh) script builds a self-contained `bx` on Linux, natively or cross-compiled. All dependencies (ICU, Boost, secp256k1, ZeroMQ, libbitcoin) are built as static libraries in a private prefix per target. Nothing is installed on the host and `sudo` is not needed.

| Target | Result | Toolchain package |
| --- | --- | --- |
| `linux` (default) | `build-linux/bx` for the build host architecture | `g++` |
| `linux-aarch64` | `build-linux-aarch64/bx` for 64-bit ARM Linux (Raspberry Pi Zero 2 W with 64-bit Raspberry Pi OS, Khadas Edge 2, Orange Pi 3W) | `g++-aarch64-linux-gnu` |
| `windows` | `build-windows/bx.exe` for 64-bit Windows (no DLLs) | `mingw-w64` |
| `all` | `windows`, `linux-x86_64` and `linux-aarch64` | |

Linux executables link only glibc dynamically, so they run on systems with the same or a newer glibc than the toolchain (2.35 on Ubuntu 22.04): Ubuntu 22.04+, Debian 12+, Raspberry Pi OS Bookworm+.

```sh
$ sudo apt-get install g++ make cmake autoconf automake libtool pkg-config git curl bzip2 \
    g++-aarch64-linux-gnu mingw-w64
$ git clone -b version3 https://github.com/enVinci/libbitcoin-explorer.git
$ cd libbitcoin-explorer
$ ./build-bx.sh --target=linux-aarch64
$ ls build-linux-aarch64/bx
```

| Option | Description |
| --- | --- |
| `--target=<list>` | Comma-separated targets (default `linux`, or `all` with `--deploy`). |
| `--deploy[=<path>]` | Package each target as `<path>/bx-<version>-<os>-<arch>.tar.gz` (default `dist/`), Linux targets also as `.deb` and `.rpm`, with `SHA256SUMS`. |
| `--formats=<list>` | Package formats of `--deploy`: `tar.gz`, `deb` and/or `rpm` (default: all). |
| `--maintainer=<identity>` | Package maintainer, `"Name <email>"` (default `$DEBFULLNAME <$DEBEMAIL>`). |
| `--without-icu` | Build without ICU (no BIP-38/BIP-39 passphrase normalization, smaller executable). |
| `--with-tests` | Also build `libbitcoin-explorer-test` and run its offline tests (Linux, `linux-aarch64` through `qemu-aarch64` if installed). |
| `--local-repos=<path>` | Build the libbitcoin libraries found in `<path>` (e.g. `<path>/libbitcoin-system`) instead of cloning them from GitHub. |
| `--build-dir=<path>` | Location of downloads and intermediate files (single target, default `./build-<target>`). |
| `--prefix=<path>` | Location of the static libraries (single target, default `<build-dir>/prefix`). |
| `--jobs=<number>` | Parallel build jobs (default: all cores). |

Downloaded archives are verified with SHA-256. Completed steps are skipped when the script is run again; delete `<build-dir>/.done-<name>` to rebuild one dependency, or `<build-dir>` to start over.

#### Deployment

`./build-bx.sh --deploy` builds all targets and packages each prefix (bx, headers, static libraries, bash completion) for `/usr/local/bx`: as `.tar.gz` for every target, and as `.deb` and `.rpm` (installing `/usr/local/bx` and `/usr/local/bin/bx`) for the Linux targets. The deb and rpm packages need `dpkg-deb` and `rpmbuild` (`sudo apt-get install rpm`).

```sh
$ ./build-bx.sh --deploy
$ ls dist
SHA256SUMS                     bx-3.8.0-linux-x86_64.tar.gz    bx_3.8.0-1_amd64.deb
bx-3.8.0-1.aarch64.rpm         bx-3.8.0-windows-x86_64.tar.gz  bx_3.8.0-1_arm64.deb
bx-3.8.0-1.x86_64.rpm          bx-3.8.0-linux-aarch64.tar.gz
$ sha256sum --check --ignore-missing SHA256SUMS
$ sudo apt install ./bx_3.8.0-1_arm64.deb                       # Debian, Ubuntu, Raspberry Pi OS
$ sudo dnf install ./bx-3.8.0-1.x86_64.rpm                      # Fedora, RHEL/Rocky 9+
$ sudo tar -xzf bx-3.8.0-linux-aarch64.tar.gz -C /usr/local    # any other Linux
$ bx help
```

On Linux bx reads its default configuration from `/usr/local/bx/etc/libbitcoin/bx.cfg` (override with `--config` or `BX_CONFIG`).

The aarch64 executables can be tried on an x86_64 host with [qemu](https://www.qemu.org) user emulation (package `qemu-user` or `qemu-user-static`), the Windows executable with [Wine](https://www.winehq.org):

```sh
$ qemu-aarch64 -L /usr/aarch64-linux-gnu build-linux-aarch64/bx bip85-mnemonic --help
$ qemu-aarch64 -L /usr/aarch64-linux-gnu build-linux-aarch64/libbitcoin-explorer-test
$ WINEDEBUG=-all wine64 build-windows/bx.exe bip85-mnemonic --help
```

The online unit tests (suite `network`) need the libbitcoin community servers and only run when selected explicitly: `libbitcoin-explorer-test --run_test=network`.

![Client Stack](https://raw.githubusercontent.com/libbitcoin/libbitcoin-build/master/img/client-stack.png)