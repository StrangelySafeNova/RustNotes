### Prototypes, and tests
For prototypes, `unwrap` and `expect` here are to be used **a lot**, since they allow you to panic at specific moments, and is thus easier to debug
For tests, the program should `panic` whenever the test fails

### When you have more information than the compiler
When you need to deal with an `Option`, but you know logically that it could never give an `Err`, you should use the `expect` and document.

```rust
use std::net::IpAddr;

let home: IpAddr = "127.0.0.1"
    .parse()
    .expect("Hardcoded IP address should be valid");
```
It is impossible for the `parse` method to return an `Err`, since we hardcoded the value. Still, we use the `expect`, since we need to unwrap the `Ok(v)`. We use that opportunity to document.

### Guidelines
Look at https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html#guidelines-for-error-handling for guidelines

### Custom types for validation
Using [[2. Structs and structure related data|structs]], we can specify a behavior

For example:
```rust
pub struct Guess {
    value: i32,
}

impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 || value > 100 {
            panic!("Guess value must be between 1 and 100, got {value}.");
        }

        Guess { value }
    }

    pub fn value(&self) -> i32 {
        self.value
    }
}
```

see https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html#creating-custom-types-for-validation for more explanation