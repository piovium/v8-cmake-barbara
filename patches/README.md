# V8 build and system STL compatibility

Apply these patches to prepared V8 checkouts before building.

```sh
git -C /path/to/v8 apply /path/to/v8-cmake/patches/system-stl-callable.patch
git -C /path/to/v8 apply /path/to/v8-cmake/patches/system-stl-constexpr.patch
git -C /path/to/v8 apply /path/to/v8-cmake/patches/v8-config-headers.patch
```

`system-stl-callable.patch` allows V8's callable signature traits to recognize
an inherited call operator. MSVC's `std::function` declares its call operator
in a base class, so its member-pointer owner differs from the callable type.
The patch deduces that owner independently without changing the signature.

`system-stl-constexpr.patch` increases Clang's constexpr evaluation budget for
`v8_base_without_compiler` in Windows Debug builds with the system STL. Sorting
V8's flag names with MSVC's checked iterators exceeds Clang's default budget.
This retains iterator checking and compile-time initialization.

`v8-config-headers.patch` makes `:gen_v8_gn` a public dependency of
`:v8_config_headers`. GN requires this because the generated `v8-gn.h` is a
public header when `v8_generate_external_defines_header` is enabled.

# Linux archive relocations

`linux-relocations.patch` applies to Chromium's **build repository** on Linux.
It disables experimental CREL relocations, which GNU ld rejects, while retaining
the pinned LLD for V8's own build tools. Exported archives use standard ELF
relocations and work with the embedding application's system linker.

```sh
git -C /path/to/v8/build apply /path/to/v8-cmake/patches/linux-relocations.patch
```

# Windows SDK and CRT selection

`windows-sdk.patch` selects SDK 10.0.26100.0 in both Chromium's toolchain
metadata and its Visual Studio environment setup. The upstream default of
10.0.28000.0 is unavailable on the Windows CI image. The patch also selects
`NTDDI_WIN11_GE`, the latest target defined by SDK 26100. Its headers omit
required declarations when given the undefined `NTDDI_WIN11_BR` macro.

`windows-runtime.patch` applies to Chromium's **build repository** (the `build/`
dependency inside a V8 checkout), not to V8 itself. It was checked against
`0e7665318ab25500acb6694530da656387a5b9e8`, the build revision in V8 16.0.141.21.

It adds `v8_cmake_use_dynamic_crt` and uses that argument in the default CRT
selection and the release CRT selection for build tools. The implementation of
each CRT configuration remains upstream. The driver sets the argument from the
consumer's `CMAKE_MSVC_RUNTIME_LIBRARY` and enables standard Debug STL iterators.

The CRT patch is only needed on Windows. Managed checkouts are patched once;
repeat builds detect the existing patch with a reverse applicability check.
Prepared Windows checkouts must have it applied before use:

```sh
git -C /path/to/v8/build apply --check /path/to/v8-cmake/patches/windows-runtime.patch
git -C /path/to/v8/build apply /path/to/v8-cmake/patches/windows-runtime.patch
git -C /path/to/v8/build apply /path/to/v8-cmake/patches/windows-sdk.patch
```

Keep this change small during version rolls, and remove it if upstream exposes
an equivalent CRT argument. The patched file retains Chromium's BSD license.
