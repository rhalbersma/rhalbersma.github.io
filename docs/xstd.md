# xstd

Three libraries that extend the C++ standard library, all in namespace `xstd`. xstd-bits builds on the other two;
xstd-ints and xstd-misc need nothing but the standard library.

```mermaid
flowchart BT
    misc["<b>xstd-misc</b><br/>C++20"]
    ints["<b>xstd-ints</b><br/>C++23"]
    bits["<b>xstd-bits</b><br/>C++23"]
    bits --> ints
    bits --> misc
    hash2(["Boost.Hash2"])
    int128(["Abseil int128<br/>Boost.Int128"])
    container(["Boost.Container<br/>Boost.DynamicBitset"])
    misc -. "opt-in hashing" .-> hash2
    ints -. "ext/ adaptors" .-> int128
    bits -. "ext/ storage and interop" .-> container
```

A solid arrow is a dependency the CMake target carries, and fetches when it is not installed. A dashed one is opt-in:
only the headers that name the library include it, and the consumer links it.

## What crosses each edge

| From | To | What it uses |
| :--- | :- | :----------- |
| xstd-bits | xstd-ints | the integer concepts that block types satisfy, `numeric_limits`, and the `<bit>` functions over a range of blocks, such as `popcount`, `countr_zero` and `bit_compress` |
| xstd-bits | xstd-misc | the storage helpers for members that may be absent, the allocator and range concepts its containers are constrained on, and the hash-algorithm concept its hashing takes |

xstd-ints and xstd-misc never include one another, which each library's own tests enforce.

## The libraries

| Library | Extends | Documentation |
| :------ | :------ | :------------ |
| [xstd-misc](https://github.com/rhalbersma/xstd-misc) | `<concepts>`, `<type_traits>`, `<utility>`, `<functional>` and `<format>`: proxy concepts, `to_underlying`, and hashing with a seeded Boost.Hash2 algorithm | [rhalbersma.github.io/xstd-misc](https://rhalbersma.github.io/xstd-misc/) |
| [xstd-ints](https://github.com/rhalbersma/xstd-ints) | `<bit>`, `<charconv>`, `<concepts>`, `<cstdint>`, `<cstdlib>`, `<limits>`, `<memory>` and `<type_traits>`, open to integer-class types such as the 128-bit integers | [rhalbersma.github.io/xstd-ints](https://rhalbersma.github.io/xstd-ints/) |
| [xstd-bits](https://github.com/rhalbersma/xstd-bits) | `std::bitset` and `std::vector<bool>`, split into bit sets, bit sequences and bit valarrays over fixed, inline and heap storage, with the algorithms over them | [rhalbersma.github.io/xstd-bits](https://rhalbersma.github.io/xstd-bits/) |
