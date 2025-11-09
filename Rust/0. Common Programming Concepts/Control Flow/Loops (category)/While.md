`while` loops call `break` when the specified condition becomes `false`

They are equivalent to using `loop` with `if` and `break`

ex.
```rust
let mut number = 3;

while number != 0 {
    println!("{number}!");
	
    number -= 1;
}
```