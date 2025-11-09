Const are declared with the `const` keyword, by convention they are all caps, seperated by undescores

```rust
const MY_CONST_VARIABLE: i32 = 40 * 5;
```

It is impossible to use `mut` to make a constant mutable
Constants can only be set to constant values, they cannot be set to a value that could be changed at runtime

CONSTANT CANNOT BE [[Shadowing|SHADOWED]]