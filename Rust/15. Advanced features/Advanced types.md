# Type aliases
We can rename a type or multiple types with `type` keyword
```rust
type Kilometers = i32;
```
Here we rename `i32` to `Kilometers`

This is useful to avoid repetition when we have multiple types and traits necessary
```rust
    type Thunk = Box<dyn Fn() + Send + 'static>;

    let f: Thunk = Box::new(|| println!("hi"));

    fn takes_long_type(f: Thunk) {
        // --snip--
    }

    fn returns_long_type() -> Thunk {
        // --snip--
    }
```

`std::io` has the following type alias:
```rust
type Result<T> = std::result::Result<T, std::io::Error>;
```

# Diverging functions

It is possible to annotate a function that returns never with `!`

This is useful (in the standard library, at least), because it allows for diverse operations despite rust's rigid type annotation syntax:

```rust
        let guess: u32 = match guess.trim().parse() {
            Ok(num) => num,
            Err(_) => continue,
        };
```
Here, `guess` **must** be of type `u32` -- so then what does `continue` return? The answer is `!`, which is never -- it does not assign a value, so rust is fine with it, since `guess` can continue to be of type `u32`

A couple of functions that return `!`:
- `panic!`
- `break`
- `loop`

# Dynamically sized types
Or *DST*s

These are types whose size are not known at compile time:
`str` from `&str` is the best example

You can't use `str` alone, you need `&str`. This is because `str` can change size, `&str` cannot (it stores the location and the length of the `str`, both cannot change size)

Every type in rust is assumed to be `Sized`, to allow for DST, we need to use the following syntax:
```rust
fn my_func<T: ?Sized>(x: &T) { ... }
```
