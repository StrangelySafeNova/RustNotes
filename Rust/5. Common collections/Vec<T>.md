### Creating a vector
Call the `Vec::new()` function, like so:
```rust
let v: Vec<i32> = Vec::new();
```

Rust can also infer what type the vector should be, based on the value you provide it, simply use the `vec!` macro
```rust
let v = vec![1, 2, 3];
```

### Updating a vector
Use the `push` method
```rust
let mut v = Vec::new();

v.push(5);
v.push(6);
v.push(7);
v.push(8);
```
It is important to note that the `push` method takes [[References|mutable reference]]
Therefore, **it is impossible to `push` if a reference is made, whether it be of the vector as a whole, or any of its elements**


### Reading elements
We can create a [[References|reference]] with `&` as normal, but we can precise the index in `[]` to reference only that specific element

```rust
let v = vec![1, 2, 3, 4, 5];
let third: &i32 = &v[2];
println!("The third element is {third}");

let third: Option<&i32> = v.get(2);
match third {
    Some(third) => println!("The third element is {third}"),
    None => println!("There is no third element."),
}
```

If a reference is made, but the element does not exist, rust will [[Unrecoverable errors|panic]]
If a `get` method is called, but the element does not exist, rust will return [[Option enum|None]]

### Iterating over a vector
It is safe, whether it is done mutably or immutably,
```rust
let v = vec![100, 32, 57];
for i in &v {
    println!("{i}");
}
```


### Vectors with enums
Vectors can only store 1 [[-1. Data Types|data type]], but [[3. Enums & pattern matching|enums]] are considered to be of the same type, even if the enum's possible choices are of different types :
```rust
    enum SpreadsheetCell {
        Int(i32),
        Float(f64),
        Text(String),
    }

    let row = vec![
        SpreadsheetCell::Int(3),
        SpreadsheetCell::Text(String::from("blue")),
        SpreadsheetCell::Float(10.12),
    ];
```


### Other
Like any other [[2. Structs and structure related data|struct]], when a vector goes [[Variable scope|out of scope]], it gets dropped

For more methods, visit https://doc.rust-lang.org/std/vec/struct.Vec.html