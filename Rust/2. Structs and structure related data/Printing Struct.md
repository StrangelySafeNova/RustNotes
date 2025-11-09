```rust
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };

    println!("rect1 is {}", rect1);
}
```
This does not compile and throws the error:
```console
error[E0277]: `Rectangle` doesn't implement `std::fmt::Display`
```

```console
   = help: the trait `std::fmt::Display` is not implemented for `Rectangle`
   = note: in format strings you may be able to use `{:?}` (or {:#?} for pretty-print) instead
```

However, changing the code to
```rust
println!("rect1 is {rect1:?}");
```
Throws the error:
```console
   = help: the trait `Debug` is not implemented for `Rectangle`
   = note: add `#[derive(Debug)]` to `Rectangle` or manually `impl Debug for Rectangle`
```

The solution is mentioned:
```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };

    println!("rect1 is {rect1:?}");
}
```
This works and outputs
```console
rect1 is Rectangle { width: 30, height: 50 }
```

If `:#?` is put instead of `:?`, the following outputs
```console
rect1 is Rectangle {
    width: 30,
    height: 50,
}
```
