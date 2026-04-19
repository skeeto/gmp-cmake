# gmp-cmake

A drop-in `CMakeLists.txt` for [GNU GMP](https://gmplib.org/), the multiple-precision arithmetic library. This repository tracks upstream GMP unmodified and adds a single top-level `CMakeLists.txt` that builds `libgmp` and `libgmpxx` with CMake instead of autotools.

The purpose is to make GMP usable from CMake-based projects via `FetchContent`, without the complications of wrapping autotools in `ExternalProject_Add`.

## Usage

Add to your project's `CMakeLists.txt`:

```cmake
include(FetchContent)
FetchContent_Declare(
  gmp
  GIT_REPOSITORY https://github.com/skeeto/gmp-cmake.git
  GIT_TAG        v6.3.0
)
FetchContent_MakeAvailable(gmp)

add_executable(my_app main.c)
target_link_libraries(my_app PRIVATE GMP::gmp)
```

For the C++ bindings, link against `GMP::gmpxx` — it transitively pulls in `GMP::gmp`:

```cmake
target_link_libraries(my_app PRIVATE GMP::gmpxx)
```

Tag names track upstream GMP versions (`v6.3.0`, etc.).

## Targets

- `GMP::gmp` — the C library (`libgmp`)
- `GMP::gmpxx` — the C++ bindings (`libgmpxx`); opt out with `-DGMP_BUILD_CXX=OFF`

## Standalone build and `find_package`

```
cmake -B build
cmake --build build
cmake --install build --prefix /usr/local
```

Downstream projects can then use:

```cmake
find_package(GMP 6.3 REQUIRED)
target_link_libraries(my_app PRIVATE GMP::gmp)   # or GMP::gmpxx
```

Options:

- `-DBUILD_SHARED_LIBS=ON` — build shared libraries instead of static (default off)
- `-DGMP_BUILD_CXX=OFF` — skip `libgmpxx` if the C++ bindings aren't needed

## Scope

A single-file CMake replacement can't match everything the autotools build does. What's included:

- `libgmp` and `libgmpxx`
- All generic-C `mpn` sources
- Inline assembly from `longlong.h` (enabled via compiler predefines like `__amd64__` / `__aarch64__`)
- 32-bit and 64-bit hosts
- Static and shared builds
- `find_package(GMP)` support via an installed `GMPConfig.cmake`

What's not:

- Hand-tuned per-CPU assembly under `mpn/<arch>/*.asm`
- Fat binaries / runtime CPU dispatch
- The autotools test suite (`make check`)
- `gmp.pc` pkg-config file

## Cross-compilation

Supported via `CMAKE_TOOLCHAIN_FILE`. The table-generator helpers
(`gen-fac`, `gen-sieve`, ...) are built with a host C compiler at
configure time so they run on the build host; the rest of the
library is built for the target. Set `CC_FOR_BUILD` in the
environment if `cc` / `gcc` / `clang` aren't on `PATH`.

Performance is below the autotools build on x86_64 / arm64 because the handwritten assembly fast paths are skipped, though `longlong.h`'s inline-asm paths still cover `umul` / `udiv` primitives. See the header comment in `CMakeLists.txt` for details.

## License

GMP is distributed under the GNU LGPL v3 and the GNU GPL v2 (dual-licensed). See `COPYING.LESSERv3` and `COPYINGv2` in this repository. The `CMakeLists.txt` inherits those terms.
