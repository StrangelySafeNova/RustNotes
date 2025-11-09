Immutable: Variable cannot be changed (default)
Mutable: Variable can be changed (use `mut`)

```rust
let a: i32 = 34;     // immutable variable
a = 10;              // compile error

let mut b: i32 = 34; // mutable variable
a = 10;              // no error, works
```

