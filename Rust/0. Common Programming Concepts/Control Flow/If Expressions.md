Example:
```rust
fn main() {
    let number = 3;

    if number < 5 {
        println!("condition was true");
    } else {
        println!("condition was false");
    }
}
```

`if` expressions are also called *arms*, like the arms in [[14. Patterns and Matching|match]] 
If no `else` is given and the output of the expression is false, the `if` block is simply skipped

The condition **must be a bool**
This does a compile error:
```rust
fn main() {
    let number = 3;

    if number {
        println!("number was three");
    }
}
```
`number` is of `i32` type, not of `bool` type

### `else if`
```rust
fn main() {
	let number = 3;

	if number == 0 {
		//code
	} else if number > 0 {
		//code
	} else {
		//code
	}
}
```
When using more than one `else if`, [[14. Patterns and Matching|match]] is recommended instead

### `if` in a `let` statement
if is an expression, and therefore can be used with let
```rust
let condition = true;
let variable = if condition { 5 } else { 2 };
```

**Be careful**, `if` expressions used like this **must output the same data type**, otherwise an error is thrown 

