`HashMap<k, V>` stores a `k` key with an associated `V` value
Note that, while keys and values must not have the same [[-1. Data Types|data type]], all keys must have the same type, and all values must have the same type
Useful for searching a value

### Creating a hash map
```rust
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Yellow"), 50);
```

Here, the `scores` hash map has keys of `String` type and values of `i32` type

### Accessing a hash map value
```rust
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Yellow"), 50);

let team_name = String::from("Blue");
let score = scores.get(&team_name).copied().unwrap_or(0);
```
`get` gets the value (which here is `10`) and returns it as `Option<&V>`, since it needs to return `None` if value is found for the key given. Then, with `copied`, we copy the value to give to `score`, instead of giving it a reference to the `scores` hash map (the type of `score` is now `Option<i32>` instead of `Option<&i32>`. Finally, we use `unwrap_or` to set `score` to `0` if no entry is found (instead of `Option::None` -- see [[Option enum]])

#### Iterating
```rust
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Yellow"), 50);

for (key, value) in &scores {
    println!("{key}: {value}");
}
```
```text
// Outputs:
Yellow: 50
Blue: 10
```


### Ownership
For elements that have the `copy` trait ([[1. Ownership#Memory and Functions Functions with return values return value|described here]]), will be copied, otherwise, **the hash map will become the owner of the values**


### Updating
There cannot be 2 of the same keys, but there can be an infinite amount of identical values, therefore, how the updating behaves depends on how you tell it to

#### Overwriting a value
```rust
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Blue"), 25);
```
The value of the key `Blue` in the `scores` hash map will now be `25`

#### Adding key-value pair only if a key doesn't already exist
```rust
use std::collections::HashMap;

let mut scores = HashMap::new();
scores.insert(String::from("Blue"), 10);

scores.entry(String::from("Yellow")).or_insert(50);
scores.entry(String::from("Blue")).or_insert(50);
```
The `entry` method checks for a value that might or might not exist, and the `or_insert` method on `entry` insert returns a mutable reference of the existing value or inserts the parameter of the key as value, and then returns a mutable reference to that value

### Updating a value based on previous value
We can use the same 2 methods as above, like so:
```rust
use std::collections::HashMap;

let text = "hello world wonderful world";

let mut map = HashMap::new();

for word in text.split_whitespace() {
    let count = map.entry(word).or_insert(0);
    *count += 1;
}
```
`map` is now equal to `{"world": 2, "wonderful": 1, "hello": 1}`

### Hashing functions
The default hash function of rust is siphash(https://en.wikipedia.org/wiki/SipHash), but it can be changed with [[Traits|traits]] or [[Packages and crates|crates]]