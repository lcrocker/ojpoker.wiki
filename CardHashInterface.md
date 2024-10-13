# CardHashInterface


This interface (`CardHashTrait` in Rust) describes a family of related
hash functions grouped into a single class with static functions.
All of the functions take an iterable of cards, which must terminate.
Many of the functions have limitations described in their respective pages.
The name of the function describes some basic attributes of the hash:

- u32() &nbsp;&nbsp;&nbsp; General-purpose 32-bit hash with possible collisions.
- u64() &nbsp;&nbsp;&nbsp; General-purpose 64-bit hash with possible collisions.
- u32c() &nbsp;&nbsp;&nbsp; 32-bit hash, collision-free if size limit is respected.
- u64c() &nbsp;&nbsp;&nbsp; 64-bit hash, ''
- u32co() &nbsp;&nbsp;&nbsp; 32-bit hash, collision-free, order-independent (hands with same cards in different order hash equal)
- u64co() &nbsp;&nbsp;&nbsp; 64-bit hash, ''
- u32cos() &nbsp;&nbsp;&nbsp; 32-bit hash, collision-free, order-independent, suit-independent
- u64cos() &nbsp;&nbsp;&nbsp; 64-bit hash, ''

### Implementations

[[FNVHash]]
&nbsp;&middot;&nbsp;
[[PositionalHash]]
&nbsp;&middot;&nbsp;
[[BitfieldHash]]
&nbsp;&middot;&nbsp;
[[PrimeHash]]

## Source code

[Dart](https://github.com/lcrocker/ojpoker/blob/main/dart/lib/cards/hashes.dart)
&nbsp;&middot;&nbsp;
[Rust](https://github.com/lcrocker/ojpoker/blob/main/rust/src/cards/hashes.rs)

## Questions, comments?
