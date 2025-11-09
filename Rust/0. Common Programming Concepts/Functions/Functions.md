### Declaring
```rust
fn functionName(param) -> return {
	// function body
}
```

### Calling

Functions are called like so:
```rust
functionName();
```

Note that functions can be accessed **even if they are defined after being called** (as long as they are in scope)

### Parameters

Parameters are declared like so:
```rust
fn add(a: i32, b: i32) -> i32 {
	// body
}

fn main() {
	add(4, 3);
}
```

Parameters **can have different data type**

### Statements and Expressions
Statements : instructions that perform some action (they **do not return a value**)
Expressions : evaluate to a resultant value

Ex.
```rust
// statement
let x = 3;
```
Since it is a statement, it does not return a value

Therefore, this results in an **[[Error]]**
```rust
let x = (let y = 3);
```
`x` cannot be given any value, since no value is stated (as `let y = 3` does not return anything)

Example of expressions:
- Calling a function
- [[Operations]]
- Calling a [[Macros]]
- A new scope block (with `{}`)

Taking the last point into account, this is possible:
```rust
let x = {
	let y = 3;
	y + 1
};
```

Here, note a couple of things,
First, this is an expression therefore, it returns a value (here `4`)
```rust
{
	let y = 3;
	y + 1
}
```
Second, the line
```rust
y = 1
```
Does not end in a semicolon. This is because **expressions do not end in semicolons**
If a semicolon was put there, the expression would become a statement, and no value would be returned

### Functions with return values

A return data can be specified with `->`, otherwise, the return value is implicitly **the value type returned by the last expression of the function**

Also, it is possible to return a value early with the `return` keyword, but the last expression is also the return value
```rust
fn five() -> i32 {
	5
}

fn main() {
	let x = five();

	println!("Wah, that's {}", x); // prints "Wah, that's 5"
}
```

The function `five()` is perfectly valid: it will simply return the last expression in the function body (here `5`)

Another example, but with parameters:
```rust
fn main() {
	let x = addOne(5);

	println!("Wah, that's {}", x)
}

fn addOne(x: i32) {
	x + 1
}
```
This is also perfectly valid

This will not compile:
```rust
fn main() {
	let x = addOne(5);

	println!("Wah, that's {}", x)
}

fn addOne(x: i32) {
	x + 1;
}
```
Because of :
```rust
x + 1;
```
The semicolon makes the function return no value, this is a problem, because:
1. We specified that there was, in fact, a return value by adding `-> i32`
2. We expect a return value to give to `x` with `let x = addOne(5);`
