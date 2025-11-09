A string literal is written `&str`
It is a reference to a string literal being stored inside the binary (i.e. directly inside the compiled program)

In the code :
```rust
let s = "Hello, world!";
```
The type of `s` is `&str`, since it only refers to the string literal, which is to be stored in the binary

Note that `&str` is an immutable reference, therefore it cannot be changed


As parameters, `&str` can accept `String`, which is an advantage, since `String` cannot take `&str`.