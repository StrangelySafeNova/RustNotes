Variables with the same name as a previously defined variables "shadow" them, they **replace** the previous variable.

```rust
let variable: String::new = "5";

let variable: i32 = variable.trim().parse().expect("Not a number!")
```

notice it is possible to shadow immutable variables
also notice the previous value of the variable can still be used