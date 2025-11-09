(Only the parts related to [[1. Ownership|ownership]] of the type are mentioned here, for more info on the type, look at [[String|this]])
While types such as [[Integers|integers]] can simply be pushed into the [[Stack and heap#Stack|stack]] when they enter the scope and popped off it when they leave, `String` data is stored in the [[Stack and heap#Heap|heap]].

[[String literal|String literals]] are different from the `String` type, the former cannot be mutated, while the latter can.

```rust
let mut s = String::from("hello"); // creates a String from a literal

s.push_str(", world!"); // push_str() appends a literal to a String

println!("{s}"); // This will print `hello, world!`

```

The difference is in [[Memory allocation|memory allocation]].