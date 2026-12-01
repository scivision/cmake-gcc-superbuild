# CMake GCC superbuild

[Configure](https://gcc.gnu.org/install/configure.html)
and build
[GCC](https://gcc.gnu.org/install/)
and find/build prerequisites natively for C, C++, Fortran languages.
Find or build GCC prerequisite libraries GMP, MPFR, and MPC from CMake.
We use ExternalProject instead of FetchContent because non-CMake packages may post-process the binary files and so FetchContent isn't suitable as we need the install step for the prerequisitess before Python.

An alternative to this CMake superbuild is our
[script using Homebrew pinning](https://gist.github.com/scivision/7b580b82b2e37a4a885757ddfdf89e04).

[Platforms](https://gcc.gnu.org/gcc-16/criteria.html)
working include:

* Linux: (ARM or Intel/AMD CPU)
* Windows Subsystem for Linux: (ARM or Intel/AMD CPU)
* macOS: Intel or Apple Silicon CPU

macOS currently requires GCC fork for Apple Silicon:

```sh
cmake -Dgcc_url=https://github.com/iains/gcc-darwin-arm64/archive/refs/heads/master-wip-apple-si.zip
```

Numerous platforms require specific patches that we don't currently implement.
The easiest way may be to clone their GCC fork as we do for Apple Silicon.

This CMake project can be more convenient than manually downloading and configuring each project.
We assume fundamental
[prerequisites](https://gcc.gnu.org/install/prerequisites.html)
such as libc, Autotools, Make, CMake are present.
The 3-stage
[compiler bootstrap](https://en.wikipedia.org/wiki/Bootstrapping_(compilers))
is enabled to help ensure a working, performant GCC.

## Prerequsites

Build prerequisites are:

* CentOS: `dnf install cmake make autoconf autoconf-archive libtool flex`
* Ubuntu: `apt install cmake make autoconf autoconf-archive libtool flex`
* macOS: `brew install cmake autoconf autoconf-archive libtool flex`

If one wishes to install GCC prerequisites via a package manager, optionally do like:

* macOS `brew install gmp mpfr libmpc isl`
* Ubuntu `apt install libgmp-dev libmpfr-dev libmpc-dev libisl-dev`

## Options

These options may be changed by adding the CMake configure arguments:

Set GCC version
: `-Dgcc_version=16.1.0`

disable ISL for Graphite optimizations
: `-Disl=off`

disable C++
: `-Dcpp=off`

disable Fortran
: `-Dfortran=off`

disable Gcov coverage tool
:`-Dgcov=off`

disable link time optimization
: `-Dlto=off`

disable Zstd
: `-Dzstd=off`

disable Zstd compression (fallback to Zlib)
: `-Dzstd=off`

We set GCC options like:

* `--disable-nls` to avoid gettext dependencies, make GCC output English only
* `--disable-multilib` to avoid building 32-bit libraries on 64-bit systems

## Build

This CMake project assumes the system already has Autotools, Make, and a new-enough C/C++ compiler.
GCC will take 10s of minutes to build, even on a powerful workstation.
The following commands build GCC and install it to ~/gcc-devel.
By default, a recent release of GCC is built using source from the
[GCC GitHub mirror](https://gcc.gnu.org/wiki/GitMirror).

```sh
cmake --workflow default
```

This script sets environment variables during the build phase to avoid missing .so messages when building GCC.

Specify a URL like
[GCC snapshots](https://gcc.gnu.org/pub/gcc/snapshots/?C=M;O=D):

```sh
cmake -Dgcc_url=https://gcc.gnu.org/pub/gcc/snapshots/LATEST-17/gcc-17-20261129.tar.xz --preset default

cmake --workflow default
```

### Apple Silicon

macOS Apple Silicon may need the
[GCC gcc-darwin-arm64 fork](https://github.com/iains/gcc-darwin-arm64/):

```sh
cmake -Dgcc_url=https://github.com/iains/gcc-darwin-arm64/archive/refs/heads/master-wip-apple-si.zip --preset default

cmake --workflow default
```

`--with-system-zlib` for macOS avoids incompatible Zlib GCC-vendored headers.
Linux is OK with or without this flag.

## Usage

Source a script like [gcc-dev.sh](./gcc-dev.sh) to use this GCC.


[Troubleshooting](./troubleshooting.md)

## Other notes

To build only prerequisites of GCC, do like:

```sh
cmake -Bbuild -Dfind=no --fresh
cmake --build build -t MPC
```

where "MPC" can be replaced by "GMP", "MPFR", or "ISL".
To build Zstd, do like:

```sh
cmake -Bbuild -Dzstd=on --fresh
cmake --build build -t zstd
```
