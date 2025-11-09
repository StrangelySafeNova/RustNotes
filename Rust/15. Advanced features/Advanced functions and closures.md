The extends [[Closures]] and [[Functions]]

# Function pointers

It is possible to pass a function as a parameter of another functions, as so (not to confuse `fn` with `Fn`) :
```rust
fn add_one(x: i32) -> i32 {
    x + 1
}

fn do_twice(f: fn(i32) -> i32, arg: i32) -> i32 {
    f(arg) + f(arg)
}
```

Note: `Fn`, `FnMut` and `FnOnce` accept `fn`, so it is usually better to use those instead of `fn` -- a scenario where you would want to use it is in something like implementing C code, which does not have closures

# Returning closures
[Jsp quand je vais utiliser ca, je te reviens](file:///home/nova/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/share/doc/rust/html/book/ch20-04-advanced-functions-and-closures.html#returning-closures)


