# xstd

xstd is a family of three header-only libraries that extend the C++ standard library. Each one takes a part of the
standard library and widens it: to more types, such as the 128-bit integers that Abseil and Boost provide, to more
shapes, such as a bit container for each of the standard containers a `std::bitset` resembles, or to more uses, such
as hashing with a seeded algorithm of the caller's choice. What the standard library already does, xstd does the same
way, under the same names, so that code reads as if the standard library had done it.

## The libraries

| Library | What it extends | Requires |
| :------ | :-------------- | :------- |
| [xstd-misc](https://rhalbersma.github.io/xstd-misc/) | Small extensions that the other two need: proxy-reference concepts, `is_specialization_of`, `to_underlying` for wrapped enumerators, and storage utilities for members that may be absent. Opt-in hashing of any type through a seeded [Boost.Hash2](https://www.boost.org/doc/libs/latest/libs/hash2/) algorithm. | C++20 |
| [xstd-ints](https://rhalbersma.github.io/xstd-ints/) | Integers: concepts, traits, limits, division, alignment, character conversion and the `<bit>` functions, open to integer-class types where the standard library is closed over the built-in integers. Abseil's and Boost's 128-bit integers qualify through two small adaptors. | C++23 |
| [xstd-bits](https://rhalbersma.github.io/xstd-bits/) | Bits: twelve containers that take over the roles of `std::bitset`, `std::vector<bool>` and `boost::dynamic_bitset`, split along the standard containers each resembles, as sets, sequences and valarrays over fixed, inline and heap storage, and as views of bits held elsewhere. Algorithms that work a block at a time. | C++23, xstd-ints, xstd-misc |

Each library's site has a reference page for every header, the design notes behind it, and the measurements that
support the design.

## How they fit together

xstd-misc and xstd-ints depend on nothing but the standard library: a third-party library is needed only by the
headers that adapt it, which a user includes by name. xstd-bits builds on both, and CMake fetches them when they are
not installed:

```text
          xstd-bits
         /         \
   xstd-ints     xstd-misc
```

## What they share

- **One namespace.** Every public name is in namespace `xstd`, whichever library defines it, so `xstd::popcount` and
  `xstd::bit_set` sit side by side. Each library's machinery is in `xstd::detail`, which plays the part of the
  standard's exposition-only names.
- **Three levels of headers.** `<xstd/ints.hpp>` includes a whole library; an umbrella per standard header it extends,
  such as `<xstd/ints/bit.hpp>` for `<bit>`, includes one part; and beneath each umbrella sits a header per entity or
  family, such as `<xstd/ints/bit/popcount.hpp>`.
- **The working draft as reference.** Each reference relates every public entity to the clause of the C++ working
  draft that specifies its counterpart, and says how the entity extends or generalizes it.
- **One CMake target each.** `xstd::misc`, `xstd::ints` and `xstd::bits`, through `find_package`, `add_subdirectory`
  or `FetchContent`, each carrying its include paths, its C++ standard and its dependencies.
- **One bar for CI.** Every library runs the same [cpp-ci](https://github.com/rhalbersma/cpp-ci) workflows: GCC,
  Clang with libstdc++ and libc++, MSVC, Clang-CL, MinGW, Apple Clang, Emscripten, Android, iOS and s390x, each on its
  stable, qualification and development release; 100% line and branch coverage; the sanitizers; Clang-Tidy, MSVC's
  `/analyze` and CodeQL; and the three ways of consuming a CMake package.

## Using them

Each library installs the same way. With CMake's `FetchContent`:

```cmake
include(FetchContent)
FetchContent_Declare(
    xstd-bits
    GIT_REPOSITORY https://github.com/rhalbersma/xstd-bits.git
    GIT_TAG main
)
FetchContent_MakeAvailable(xstd-bits)

target_link_libraries(my_target PRIVATE xstd::bits)
```

Pin `GIT_TAG` to a release from the library's releases page, or use `find_package(xstd-bits CONFIG REQUIRED)` against
an installed copy. Each library's README gives its own example.
