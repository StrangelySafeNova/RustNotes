
## [[Match with enums]]
```rust
match VALUE {
    PATTERN => EXPRESSION,
    PATTERN => EXPRESSION,
    PATTERN => EXPRESSION,
}
```
The main requirement with the match pattern matching is that it must be exhaustive

## [[if let]]

`if let` (and subsequent `else if let`) covers a single match

```rust
if let PATTERN = VALUE {
	EXPRESSION
} else if let PATTERN = VALUE {
	EXPRESSION
}
```
Note: it can be used in conjunction with [[If Expressions]] like `else if` and `else`

Logic: the `PATTERN` is to match the value, however, a [[Refutability|refutable match]] is used. Therefore, if the pattern can match, it executes `EXPRESSION`, otherwise, not
Ex:
```rust
if let Some(x) = some_value_option {
	println!("Hello");
};
```
Here, `Some(x)` matches only with `some_value_option` if its value is `Some(_)`, otherwise it does not match


## while let

Similar to if let
```rust
while let PATTERN = VALUE {
	EXPRESSION
}
```

Runs `EXPRESSION` while `PATTER` equals `VALUE`


## `for` loops
[Link to doc](file:///home/nova/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/share/doc/rust/html/book/ch19-01-all-the-places-for-patterns.html#for-loops)

## `let` statements
[Link to doc](file:///home/nova/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/share/doc/rust/html/book/ch19-01-all-the-places-for-patterns.html#let-statements)
Technically, a `let` statement is a pattern!

```rust
let PATTERN = EXPRESSION;
```

## function parameters
[Link to doc](file:///home/nova/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/share/doc/rust/html/book/ch19-01-all-the-places-for-patterns.html#function-parameters)
In a similar fashion as `let` statements, function parameters are also a pattern