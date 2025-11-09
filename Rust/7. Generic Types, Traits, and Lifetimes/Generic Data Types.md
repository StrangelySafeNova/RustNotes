### For [[Functions|function]] definition
Consider the following:
```rust
fn largest_i32(list: &[i32]) -> &i32 {
    let mut largest = &list[0];

    for item in list {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn largest_char(list: &[char]) -> &char {
    let mut largest = &list[0];

    for item in list {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let result = largest_i32(&number_list);
    println!("The largest number is {result}");

    let char_list = vec!['y', 'm', 'a', 'q'];

    let result = largest_char(&char_list);
    println!("The largest char is {result}");
}
```

We can eliminate the duplication of `largest_i32` and `largest_char` with generic types

To declare a function with a type, we do like so:
```rust
fn largest<T>(list: &[T]) -> &T {
```
(Note that we need to add a [[Traits|trait]] for this to compile, which is explained in the relevant page)

### For [[2. Structs and structure related data|structs]]
We can also add generics to structs:
```rust
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let integer = Point { x: 5, y: 10 };
    let float = Point { x: 1.0, y: 4.0 };
}
```
Note that, while the type of the struct `point` can be of any type, it cannot be of multiple types simultaneously

For different types, we can use multiple generics:
```rust
struct Point<T, U> {
    x: T,
    y: U,
}

fn main() {
    let both_integer = Point { x: 5, y: 10 };
    let both_float = Point { x: 1.0, y: 4.0 };
    let integer_and_float = Point { x: 5, y: 4.0 };
}
```


### For [[3. Enums & pattern matching|enums]]
The best example is the [[Option enum]]
```rust
enum Option<T> {
    Some(T),
    None,
}
```

Or with multiple types, with [[Recoverable errors#Result enum|Result enum]]:
```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

### For [[Methods|methods]]
Like so:
```rust
struct Point<T> {
    x: T,
    y: T,
}

impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.x
    }
}

fn main() {
    let p = Point { x: 5, y: 10 };

    println!("p.x = {}", p.x());
}
```
Note that we need to precise on the `impl` that we use generic types
This makes rust recognize that the `<T>` in `Point` is a generic type, rather than a [[-1. Data Types|hard type]]

Note that the names must not be the same
```rust
struct Point<X1, Y1> {
    x: X1,
    y: Y1,
}

impl<X1, Y1> Point<X1, Y1> {
    fn mixup<X2, Y2>(self, other: Point<X2, Y2>) -> Point<X1, Y2> {
        Point {
            x: self.x,
            y: other.y,
        }
    }
}

fn main() {
    let p1 = Point { x: 5, y: 10.4 };
    let p2 = Point { x: "Hello", y: 'c' };
	
    let p3 = p1.mixup(p2);
	
    println!("p3.x = {}, p3.y = {}", p3.x, p3.y);
}
```

### Performance
Using generics vs hard data types **does not affect performance**
https://doc.rust-lang.org/book/ch10-01-syntax.html#performance-of-code-using-generics