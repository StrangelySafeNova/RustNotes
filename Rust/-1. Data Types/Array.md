Arrays are a list of data that **all use the same type** (for different types, use [[Tuple|tuples]]) **and of fixed size**
Declared like so:
```rust
let a = [1, 2, 3, 4, 5];

// explicitely
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

When declaring implicitly, the declaration uses brackets for `[type; length]`, where `type` is a [[-1. Data Types|data type]], and `length` is the number of element in the list

### Duplicates
It is possible to declare an array with multiple identical elements like so:
```rust
let a = [3; 5];
```
This uses the format `[element; number of times]` where `element` is the element that is duplicated, and `number of time` is how many times the element is duplicated. 
This is therefore identical:
```rust
let a = [3; 5];
let a = [3, 3, 3, 3, 3];
```

### Accessing
Array elements can be accessed like so:
```rust
let a: [i32; 5] = [10, 20, 30, 40, 50];

let b = a[0]; // b = 10
```

**Accessing an index that does not exist will result in [[Unrecoverable errors|panic]]***