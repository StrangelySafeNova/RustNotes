The `Option` [[3. Enums & pattern matching|enum]] is one of the ways to express a Null value in Rust (as there is no official Null [[-1. Data Types|data type]])

```rust
enum Option<T> {
    None,
    Some(T),
}
```
The `Option` `enum` is so used, there is no need to put `Option::None`, we can simply write `None`
The `<T>` tells us `Option` can be of any type, like so:
```rust
    let some_number = Some(5);
    let some_char = Some('e');

    let absent_number: Option<i32> = None;
```

This is useful, since `Option<i32>` and `i32` are NOT the same type, and therefore cannot simply be interchanged. You must first convert it to `i32`, to then use it.
This solves the most common mistake with null types: assuming something is null when it is not


### [[Match with enums|Matching]]
As mentioned above, since `Option<T>` is so often used, putting nothing is valid:
```rust
    fn plus_one(x: Option<i32>) -> Option<i32> {
        match x {
            None => None,
            Some(i) => Some(i + 1),
        }
    }

    let five = Some(5);
    let six = plus_one(five);
    let none = plus_one(None);
```