## Integer Overflow
An integer overflow is made by putting a value beyond what a [[Integers|number variable]] can handle (ex. putting the value `256` on a `u8`)

It can result in one of two behaviors
1. When in debug compiling
	Rust will [[Unrecoverable errors|panic]], ending the compiling and throwing an error
2. When in release compiling
	Rust will wrap the value (ex. on a `u8`, the value `256` will instead become `0`)


To explicitly handle the possibility of overflow, you can use these families of methods provided by the standard library for primitive numeric types:

- Wrap in all modes with the `wrapping_*` methods, such as `wrapping_add`.
- Return the `None` value if there is overflow with the `checked_*` methods.
- Return the value and a boolean indicating whether there was overflow with the `overflowing_*` methods.
- Saturate at the value’s minimum or maximum values with the `saturating_*` methods.