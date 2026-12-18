# Rein Halbersma

C++ libraries that extend the standard library, and the board-game libraries built on them. Everything here is
header-only, open source under the [Boost Software License](https://www.boost.org/LICENSE_1_0.txt), and tested on
the stable, qualification and development releases of GCC, Clang and MSVC.

## xstd: extensions to the C++ standard library

Three libraries that do what the standard library does, for more types and with fewer limits. They share one
namespace, `xstd`, and one set of conventions. [The xstd overview](xstd.md) introduces them together.

| Library | Extends | Documentation |
| :------ | :------ | :------------ |
| [xstd-misc](https://github.com/rhalbersma/xstd-misc) | `<concepts>`, `<type_traits>`, `<utility>`, `<functional>`, `<format>` | [rhalbersma.github.io/xstd-misc](https://rhalbersma.github.io/xstd-misc/) |
| [xstd-ints](https://github.com/rhalbersma/xstd-ints) | `<bit>`, `<charconv>`, `<concepts>`, `<cstdint>`, `<cstdlib>`, `<limits>`, `<memory>`, `<type_traits>` | [rhalbersma.github.io/xstd-ints](https://rhalbersma.github.io/xstd-ints/) |
| [xstd-bits](https://github.com/rhalbersma/xstd-bits) | `<bitset>`, `<vector>`, `<valarray>`, `<set>`, `<span>`, `<algorithm>` | [rhalbersma.github.io/xstd-bits](https://rhalbersma.github.io/xstd-bits/) |

## Tooling

[cpp-ci](https://github.com/rhalbersma/cpp-ci) holds the GitHub Actions workflows the libraries share: the compiler
ladders, the sanitizers, Clang-Tidy, coverage, CodeQL and the documentation sites, each library calling them at one
pinned commit.
