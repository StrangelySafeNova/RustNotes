Not to be confused with [[String literal|string literal]] (`&str`)

A `String` is essentially a [[Vec<T>]], but with extra guarantees, restrictions, and other good stuff (therefore, a lot of vector methods also apply to `String`s)

### Creating a String
```rust
let mut s = String::new();
```
or
```rust
let data = "initial contents";

let s = data.to_string();

// the method also works on a literal directly:
let s = "initial contents".to_string();
```
or
```rust
let s = String::from("initial contents");
```

Strings are UTF-8 formated, therefore making things like this possible:
```rust
let s = String::new("こんにちは")
```


### Updating a String
... can be done with `push` or `push_str`
```rust
let mut s = String::from("foo");
s.push_str("bar");
```

Note that `push_str` does NOT take ownership of the inputted string
```rust
    let mut s1 = String::from("foo");
    let s2 = "bar";
    s1.push_str(s2);
    println!("s2 is {s2}");
```
This compiles

The method `push` adds a single character to the string
```rust
let mut s = String::from("lo");
s.push('l');
// prints lol
```


### Concatenation
```rust
let s1 = String::from("Hello, ");
let s2 = String::from("world!");
let s3 = s1 + &s2; // note s1 has been moved here and can no longer be used
```
Note that `+` calls the `add` function, which takes ownership of the input
The `add` function can only add a `String` and a `&str`, which seems to contradict the above, but since we provided a `&String`, rust smartly [[Dereferencing|derefs]] it and converts it into a `&str`
It is impossible to add 2 `String`s (at least with the `add` function)

We can also use `format!` macro, to now cat 2 `Strings`
```rust
let s1 = String::from("tic");
let s2 = String::from("tac");
let s3 = String::from("toe");

let s = format!("{s1}-{s2}-{s3}");
// Outs: tic-tac-toe
```


### Indexing into Strings
Very bad idea
Refer to https://doc.rust-lang.org/book/ch08-02-strings.html#indexing-into-strings

### Slicing Strings
Equally a bad idea
Refer to https://doc.rust-lang.org/book/ch08-02-strings.html#slicing-strings


### Iterating Strings
With the `char` method:
```rust
for c in "Зд".chars() {
    println!("{c}");
}
```
```text
// Outputs:
З
д
```

With the `bytes` method:
```rust
for b in "Зд".bytes() {
    println!("{b}");
}
```
```text
// Outputs:
208
151
208
180
```
(Unicode scalar values are made of more than 1 byte)