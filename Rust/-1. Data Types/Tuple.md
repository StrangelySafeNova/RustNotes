Like an [[Array|array]] that can store values of different types
```rust
let tup: (i32, f64, u8) = (500, 6.4, 1);
```

Can be [[Pattern Syntax#Destructuring to break values appart|destructured]]
```rust
// can be assigned a value
let (a, b, c) = tup;
// a == 500
// b == 6.4
// c == 1
```

### Accessing
Can be accessed with a `.`
```rust
let x: (i32, f64, u8) = (500, 6.4, 1);

let five_hundred = x.0;   // 500
let six_point_four = x.1; // 6.4
let one = x.2;            // 1
```


### Unit type
A tuple without any value is called a unit type,
It represents no value
It type and value is declared with `()`
