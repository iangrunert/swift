# Cross-compiling Swift for Windows with `clang`

This document describes how to cross compile Swift for Windows on a non-Windows
host. For more context on the status of Swift on Windows in general, see
[Getting Started with Swift on Windows](./Windows.md)

## Building a Swift project for Windows from Linux (or macOS)

The Swift compiler can build executables, DLLs and static libraries for
Windows on a non-Windows host. You need three things:

1. **A Swift toolchain for the host**, together with `clang` and `lld-link`
   (from the Swift toolchain or from your distribution's LLVM packages)
   available on `PATH`, next to `swiftc`, or in the `-tools-directory`.
2. **A Swift SDK for Windows**: the standard library and runtime built for the
   Windows target (`Swift.swiftmodule`, `swiftCore.lib`, `swiftrt.obj`, ...).
   This is the `Windows.sdk` directory shipped in the Windows toolchain
   (`Platforms/Windows.platform/Developer/SDKs/Windows.sdk`), which can be
   copied to the host, or one built as described in the
   [section below](#building-the-swift-sdk-for-windows).
3. **The Windows SDK and the Visual C++ tools** (headers and import libraries
   such as `ucrt.lib`, `msvcrt.lib` and `kernel32.lib`). These are subject to
   Microsoft's license terms. One way to obtain them on a non-Windows host is
   [`xwin`](https://github.com/Jake-Shadle/xwin):

   ```bash
   xwin --accept-license --arch x86_64,aarch64 \
     splat --use-winsysroot-style --preserve-ms-arch-notation --output /opt/winsysroot
   ```

   On case-sensitive file systems, the headers and libraries must also be
   reachable with the spellings used by `#include` directives and by
   `/DEFAULTLIB` directives; `xwin splat` creates the needed symbolic links.

Then pass the location of each of these to `swiftc`:

```bash
WINSYSROOT=/opt/winsysroot
swiftc -target x86_64-unknown-windows-msvc \
  -sdk /path/to/Windows.sdk \
  -windows-sdk-root "${WINSYSROOT}/Windows Kits/10" \
  -windows-sdk-version 10.0.22621.0 \
  -visualc-tools-root "${WINSYSROOT}/VC/Tools/MSVC/14.40.33807" \
  main.swift -o main.exe
```

`-windows-sdk-version` may be omitted to use the newest Windows SDK found
under `-windows-sdk-root`. `-visualc-tools-root` names a specific toolset
directory (the one that contains `include` and `lib`).

The options are used for:

* **Compiling**: the frontend uses them to find the C runtime and Windows SDK
  headers, and overlays Swift's module maps (`ucrt.modulemap`,
  `winsdk.modulemap`, `vcruntime.modulemap`, ...) from `<sdk>/usr/share` onto
  them, so that C modules such as `ucrt` and `WinSDK` can be imported.
* **Linking**: the driver forwards them to `clang` as
  `-Xmicrosoft-windows-sdk-root`, `-Xmicrosoft-windows-sdk-version`,
  `-Xmicrosoft-visualc-tools-root` and `-Xmicrosoft-visualc-tools-version`, so
  that the import libraries are found.

When not running on Windows, the driver uses LLVM's tools instead of the
Microsoft ones, which are only available on Windows:

* executables and DLLs are linked with `lld-link` (via `clang -fuse-ld=lld`)
  rather than `link.exe`;
* static libraries (`-emit-library -static`) are created with
  `lld-link /lib` rather than `lib.exe` (`link /lib`).

An explicit `-use-ld=` always takes precedence. If `-tools-directory` is given,
the linker and the librarian are looked up in that directory first.

The resulting binaries depend on the Swift runtime DLLs (`swiftCore.dll`,
...), which need to be deployed next to the executable or be on the `Path`
on the Windows machine, unless `-static-stdlib` is used.

> **Note:** the cross-compilation support described in this section is
> implemented in the C++ driver that is part of this repository. To use it
> with a toolchain whose `swiftc` is the
> [new driver](https://github.com/swiftlang/swift-driver), pass
> `-disallow-use-new-driver` or set `SWIFT_USE_OLD_DRIVER=1`.

## Building the Swift SDK for Windows

The following steps describe how to build the Swift runtime and standard
library for Windows on a non-Windows host.

### 1. Set up Visual Studio environment variables
Building for Windows requires that the Visual Studio environment variables are
setup similar to the values on Windows. Currently, the runtime has been tested
to build against the Windows 10 SDK at revision 10.10.586.

```bash
# Visual Studio 2015 does not have VCToolsInstallDir, use VCINSTALLDIR's value
export UCRTVersion=10.0.10586.0
export UniversalCRTSdkDir=".../Windows Kits/10"
export VCToolsInstallDir=".../Microsoft Visual Studio/2017/Community"
```

### 2. Set up the `visualc` and `ucrt` modules
The `ucrt.modulemap` located at
`swift/stdlib/public/Platform/ucrt.modulemap` needs to be copied into
`${UniversalCRTSdkDir}/Include/${UCRTVersion}/ucrt` as `module.modulemap`. The
`visualc.modulemap` located at `swift/stdlib/public/Platform/visualc.modulemap`
needs to be copied into `${VCToolsInstallDir}/include` as `module.modulemap`

### 3. Configure the runtime to be built with the just built `clang`
Ensure that we use the tools from the just built LLVM and `clang` tools to 
build the Windows SDK. You will need to pass a few extra options to cmake via
the `build-script` invocation to achieve this. You will need to expand out the
path where `llvm-ar` and `llvm-ranlib` are built. These are needed to correctly
build the static libraries. Note that cross-compiling will require the use of
`lld`. Ensure that `lld-link.exe` is available to clang via your path.

#### macOS

```bash
--extra-cmake-options=-DSWIFT_BUILD_RUNTIME_WITH_HOST_COMPILER=FALSE,\
-DCMAKE_AR=<path to llvm-ar>,\
-DCMAKE_RANLIB=<path to llvm-ranlib>,\
-DSWIFT_SDKS='OSX;WINDOWS'
```

#### Linux

For Linux, you will need to build the Linux SDK instead of the macOS SDK by
replacing the cmake option with `-DSWIFT_SDKS='LINUX;WINDOWS'`.

### 4. Build the Swift runtime and standard library with `ninja`
From the build directory, you can build the Swift runtime and standard library
for Windows using `ninja swiftCore-windows-x86_64`.
