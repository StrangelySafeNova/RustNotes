Rust uses the `panic!` macro in one of two situations:
- The program does something that will make rust panic
- We explicitly call the `panic!` macro


```rust
fn main() {
    panic!("crash and burn");
}
```
This will make the program panic at runtime, and show the message `crash and burn`
However, the error only shows where the `panic!` macro was called, not where what caused it to be called is.

We can put the environment variable `RUST_BACKTRACE=1` in out program to get the a backtrace to the source of the panic


### Aborting
By default, these panics will print a failure message, unwind, clean up the stack, and quit.
If we don't want the program to unwind (which means that rust walks back and cleans up anything on the stack by going through functions) -- if it takes more time, and instead let the operating system do it, can do this (note that the following will only work for releases):
Cargo.toml
```toml
[profile.release]
panic = 'abort'
```
