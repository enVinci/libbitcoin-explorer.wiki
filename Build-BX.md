Bitcoin Explorer provides a simple installer for building from sources on **Linux** and **OSX** as well as Visual Studio projects for **Windows**. Sources can also be built manually using Autotools. **Windows**, 64-bit **ARM Linux** and **Android** ([Termux](https://termux.dev)) executables can also be cross-compiled on Linux, see [below](#self-contained-builds-cross-compilation-and-deployment).

Please see build instructions in the [README](https://github.com/enVinci/libbitcoin-explorer/blob/version3/README.md) file, in particular:

* [Building with All Features](https://github.com/enVinci/libbitcoin-explorer/blob/version3/README.md#building-with-all-features) (ICU, BIP-38/39/85, CurveZMQ):
  `./install-cmake.sh --with-icu --build-icu --build-boost --build-zmq --disable-shared --prefix=/usr/local/bx`
* [Building Local Changes on Linux](https://github.com/enVinci/libbitcoin-explorer/blob/version3/README.md#building-local-changes-on-linux): add `--local-repos=<path>` to build local checkouts (e.g. `$HOME/Downloads/libbitcoin-system`) instead of cloning them from GitHub, or rebuild only the changed projects with cmake.

### Self-contained builds, cross-compilation and deployment

The [`build-bx.sh`](https://github.com/enVinci/libbitcoin-explorer/blob/version3/build-bx.sh) script builds a self-contained `bx` on Linux, natively or cross-compiled for Windows, 64-bit ARM Linux and Android (Termux). All dependencies (ICU, Boost, secp256k1, ZeroMQ, libbitcoin) are built as static libraries in a private prefix per target. Nothing is installed on the host and `sudo` is not needed.

| Target | Result | Toolchain package |
| --- | --- | --- |
| `linux` (default) | `build-linux/bx` for the build host architecture | `g++` |
| `linux-aarch64` | `build-linux-aarch64/bx` for 64-bit ARM Linux (Raspberry Pi with 64-bit Raspberry Pi OS) | `g++-aarch64-linux-gnu` |
| `android-aarch64` | `build-android-aarch64/bx` for 64-bit ARM Android 7.0+ in Termux | Android NDK r30, downloaded automatically (`unzip`) |
| `windows` | `build-windows/bx.exe` for 64-bit Windows (no DLLs) | `mingw-w64` |
| `all` | `windows`, `linux-x86_64`, `linux-aarch64` and `android-aarch64` | |

Linux executables link only glibc dynamically, so they run on systems with the same or a newer glibc than the toolchain (2.35 on Ubuntu 22.04): Ubuntu 22.04+, Debian 12+, Raspberry Pi OS Bookworm+. Android executables link only `libc`, `libm` and `libdl` of Android dynamically and are aligned for 16 KB memory pages (Android 15+ devices).

```sh
$ sudo apt-get install g++ make cmake autoconf automake libtool pkg-config git curl bzip2 patch \
    unzip g++-aarch64-linux-gnu mingw-w64
$ git clone -b version3 https://github.com/enVinci/libbitcoin-explorer.git
$ cd libbitcoin-explorer
$ ./build-bx.sh --target=linux-aarch64
$ ls build-linux-aarch64/bx
```

| Option | Description |
| --- | --- |
| `--target=<list>` | Comma-separated targets (default `linux`, or `all` with `--deploy`). |
| `--deploy[=<path>]` | Package each target as `<path>/bx-<version>-<os>-<arch>.tar.gz` (default `dist/`), Linux targets also as `.deb` and `.rpm`, Android as Termux `.deb`, with `SHA256SUMS`. |
| `--formats=<list>` | Package formats of `--deploy`: `tar.gz`, `deb` and/or `rpm` (default: all). |
| `--maintainer=<identity>` | Package maintainer, `"Name <email>"` (default `$DEBFULLNAME <$DEBEMAIL>`). |
| `--without-icu` | Build without ICU (no BIP-38/BIP-39 passphrase normalization, smaller executable). |
| `--with-tests` | Also build `libbitcoin-explorer-test` and run its offline tests (Linux, `linux-aarch64` through `qemu-aarch64` if installed). For `android-aarch64` the tests are only built, run them in Termux (see below). |
| `--local-repos=<path>` | Build the libbitcoin libraries found in `<path>` (e.g. `<path>/libbitcoin-system`) instead of cloning them from GitHub. |
| `--ndk=<path>` | Android NDK r27+ for `android-aarch64` (default `$ANDROID_NDK_HOME`, otherwise NDK r30 is downloaded into the build directory, x86_64 hosts only). |
| `--build-dir=<path>` | Location of downloads and intermediate files (single target, default `./build-<target>`). |
| `--prefix=<path>` | Location of the static libraries (single target, default `<build-dir>/prefix`). |
| `--jobs=<number>` | Parallel build jobs (default: all cores). |

Downloaded archives are verified with SHA-256. Completed steps are skipped when the script is run again; delete `<build-dir>/.done-<name>` to rebuild one dependency, or `<build-dir>` to start over.

#### Deployment

`./build-bx.sh --deploy` builds all targets and packages each prefix (bx, headers, static libraries, bash completion) for `/usr/local/bx`: as `.tar.gz` for every target, and as `.deb` and `.rpm` (installing `/usr/local/bx` and `/usr/local/bin/bx`) for the Linux targets. The Android target is packaged for `$PREFIX/opt/bx` of Termux, as `.tar.gz` and as Termux `.deb` (installing `$PREFIX/opt/bx` and `$PREFIX/bin/bx`). The deb and rpm packages need `dpkg-deb` and `rpmbuild` (`sudo apt-get install rpm`).

```sh
$ ./build-bx.sh --deploy
$ ls dist
bx_3.8.0-1_aarch64.deb  bx_3.8.0-1_arm64.deb             bx-3.8.0-linux-aarch64.tar.gz   SHA256SUMS
bx-3.8.0-1.aarch64.rpm  bx-3.8.0-1.x86_64.rpm            bx-3.8.0-linux-x86_64.tar.gz
bx_3.8.0-1_amd64.deb    bx-3.8.0-android-aarch64.tar.gz  bx-3.8.0-windows-x86_64.tar.gz
$ sha256sum --check --ignore-missing SHA256SUMS
$ sudo apt install ./bx_3.8.0-1_arm64.deb                       # Debian, Ubuntu, Raspberry Pi OS
$ sudo dnf install ./bx-3.8.0-1.x86_64.rpm                      # Fedora, RHEL/Rocky 9+
$ sudo tar -xzf bx-3.8.0-linux-aarch64.tar.gz -C /usr/local    # any other Linux
$ bx help
```

Debian and Ubuntu name the architectures `amd64` (x86_64) and `arm64` (aarch64), rpm and Termux `x86_64` and `aarch64`, so the packages of each target are:

| Target | `.deb` (Debian, Ubuntu, Raspberry Pi OS) | `.rpm` (Fedora, RHEL, Rocky) | `.tar.gz` |
| --- | --- | --- | --- |
| `linux-x86_64` | `bx_3.8.0-1_amd64.deb` | `bx-3.8.0-1.x86_64.rpm` | `bx-3.8.0-linux-x86_64.tar.gz` |
| `linux-aarch64` | `bx_3.8.0-1_arm64.deb` | `bx-3.8.0-1.aarch64.rpm` | `bx-3.8.0-linux-aarch64.tar.gz` |
| `android-aarch64` | `bx_3.8.0-1_aarch64.deb` (Termux only) | | `bx-3.8.0-android-aarch64.tar.gz` |
| `windows` | | | `bx-3.8.0-windows-x86_64.tar.gz` |

On Android install [Termux](https://termux.dev) (F-Droid or GitHub), copy `bx_3.8.0-1_aarch64.deb` to the phone, e.g. into `Download` (run `termux-setup-storage` once), and install it in Termux without root:

```sh
$ cp ~/storage/downloads/bx_3.8.0-1_aarch64.deb ~
$ apt install ./bx_3.8.0-1_aarch64.deb      # or: tar -xzf bx-3.8.0-android-aarch64.tar.gz -C $PREFIX/opt
$ bx help
```

On Linux bx reads its default configuration from `/usr/local/bx/etc/libbitcoin/bx.cfg` (override with `--config` or `BX_CONFIG`), in Termux from `$PREFIX/opt/bx/etc/libbitcoin/bx.cfg`.

The aarch64 executables can be tried on an x86_64 host with [qemu](https://www.qemu.org) user emulation (package `qemu-user` or `qemu-user-static`), the Android executables in the [Termux Docker image](https://github.com/termux/termux-docker) (with `qemu-user-static`), the Windows executable with [Wine](https://www.winehq.org):

```sh
$ qemu-aarch64 -L /usr/aarch64-linux-gnu build-linux-aarch64/bx bip85-mnemonic --help
$ qemu-aarch64 -L /usr/aarch64-linux-gnu build-linux-aarch64/libbitcoin-explorer-test
$ docker run --rm --platform linux/arm64 -v $PWD/build-android-aarch64:/mnt:ro \
    termux/termux-docker:aarch64 /mnt/libbitcoin-explorer-test
$ WINEDEBUG=-all wine64 build-windows/bx.exe bip85-mnemonic --help
```

Android executables need the Android C library and dynamic linker, so plain qemu cannot run them; the Termux image provides that runtime. On the phone, copy `build-android-aarch64/libbitcoin-explorer-test` (built with `--with-tests`) into the Termux home directory (the shared storage is not executable) and run it there after `chmod +x`.

The online unit tests (suite `network`) need the libbitcoin community servers and only run when selected explicitly: `libbitcoin-explorer-test --run_test=network`.

![Client Stack](https://raw.githubusercontent.com/libbitcoin/libbitcoin-build/master/img/client-stack.png)
