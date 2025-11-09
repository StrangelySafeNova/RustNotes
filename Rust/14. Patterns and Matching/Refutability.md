Patterns are either *refutable* or *irrefutable*

An irrefutable pattern *cannot fail* (for example, a `let` statement) -- it matches **everything**
A refutable pattern *can fail* (for example, matching `Some(x)`, as if it is `None`, it cannot match)

# Accepting irrefutable only
Function parameters, `let` statements, and `for` loops only accept irrefutable patterns

# Accepts irrefutable and refutable (with warning)
`if let`, `while let`, and `let`-`else` will also accept irrefutable and refutable statements, but will **throw a warning at *irrefutable* statements** (as they are designed to handle a refutable statement's failure)


# Example

```rust
let Some(x) = some_value_option;
```
Here, rust throws an error, as `Some(_)` only matches if `some_value_option` is `Some(_)` (obviously), therefore, if it does not match, it cannot create a variable -- which it cannot allow, so it throws an error

To fix this, match all possible patterns, such as with an `if let` statement

