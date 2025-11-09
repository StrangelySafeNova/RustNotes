A slice type looks like this:
```rust
let s = String::from("hello world");

let hello = &s[0..5];
let world = &s[6..11];
```
`hello` is a reference to `"hello"` from `s`, and `world` is a reference to `"world"` from `s`

It references to the *part of a variable* instead of the whole variable

For the above example, it would illustrate to something like this
![[Pasted image 20241109215730.png]]

With the `..` range syntax, multiple things can be inferred if needed (see [[Pattern Syntax#Ignoring the remaining part of a value with `..`]])
```rust
let greeting = String::from("hello world");

let start = &greeting[..5];
let end = &greeting[6..];
let all = &greeting[..];
```

`[..5]` will infer that the start of the slice is `0`
`[6..]` will infer that the end of the slice is the end of the `String`
`[..]` will infer that the start of the slice is `0` and the end of the slice is the end of the `String`

It is also possible to replace numerical value with integer variables


A string slice is a [[String literal|string literal]]

### Other slices
```rust
let a = [1, 2, 3, 4, 5];

let slice = &a[1..3];

assert_eq!(slice, &[2, 3]);
```
For an array, slicing works the same
(probably for tuples too?)