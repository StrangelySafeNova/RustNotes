Taking [[String (ownership)|String]] as an example,

While the [[String literal|string literal]] can easily accessed, since we know their length, they can be simply hardcoded at compile time.

However, [[String|strings]] cannot

Using this example:
```rust
let mut s = String::from("hello");

s.push_str(", world!"); // push_str() appends a literal to a String

println!("{s}"); // This will print `hello, world!`
```
1. The memory is requested at runtime with `String::from`
2. the memory is **automatically returned once the variable containing it goes out of scope**


### Be careful
```rust
let x = 5;
let y = x;
```
This behaves as one would expect, since `5` is part of the stack, it is simply copied

However,
```rust
let s1 = String::from("hello");
let s2 = s1;
```
This might behave unexpectedly

Here is the line
```rust
let s1 = String::from("hello");
```
![[Pasted image 20241109145037.png]]

The second line,
```rust
let s2 = s1;
```
looks like this:
![[Pasted image 20241109145521.png]]

It does **not** look like this:
![[Pasted image 20241109145214.png]]
as this would be too memory expensive


This might lead to unexpected behavior
For example, this code does **not** compile:
```rust
let s1 = String::from("hello");
let s2 = s1;

println!("{s1}, world!");
```
Output:
```bash
$ cargo run
   Compiling ownership v0.1.0 (file:///projects/ownership)
error[E0382]: borrow of moved value: `s1`
 --> src/main.rs:5:15
  |
2 |     let s1 = String::from("hello");
  |         -- move occurs because `s1` has type `String`, which does not implement the `Copy` trait
3 |     let s2 = s1;
  |              -- value moved here
4 |
5 |     println!("{s1}, world!");
  |               ^^^^ value borrowed here after move
  |
  = note: this error originates in the macro `$crate::format_args_nl` which comes from the expansion of the macro `println` (in Nightly builds, run with -Z macro-backtrace for more info)
help: consider cloning the value if the performance cost is acceptable
  |
3 |     let s2 = s1.clone();
  |                ++++++++

For more information about this error, try `rustc --explain E0382`.
error: could not compile `ownership` (bin "ownership") due to 1 previous error
```


### Copying instead of allocating with `clone`
To create a copy of the variable, the method `clone` can be called, like so:
```rust
let s1 = String::from("hello");
let s2 = s1.clone();

println!("s1 = {s1}, s2 = {s2}");
```

### Stack only data
When the variable type has the `Copy` trait, the method `clone` does not do anything, since the variable is simply copied

This is why the following is valid:
```rust
let x = 5;
let y = x;

println!("x = {x}, y = {y}");
```

Types that have the `Copy` trait include :
- All the integer types, such as `u32`.
- The Boolean type, `bool`, with values `true` and `false`.
- All the floating-point types, such as `f64`.
- The character type, `char`.
- Tuples, if they only contain types that also implement `Copy`. For example, `(i32, i32)` implements `Copy`, but `(i32, String)` does not.