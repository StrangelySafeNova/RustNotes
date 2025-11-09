To define a method, we use the same `fn` keyword as a function. We do it under an implementation, under `impl`

Like so:
```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };
	
    println!(
        "The area of the rectangle is {} square pixels.",
        rect1.area()
    );
}
```

Notice that the parameter is not `rectangle: &Rectangle`, but `&self`. It is possible to take a mutable reference to `self` with `&mut self`, it is also possible to directly take `self` as a parameter 

Functions defined inside the implementation are methods, and can be accessed with a dot keyword

It is possible to have the same name as a field and a method, since a `()` present will indicate that it is the method, whereas none will indicate it is the field
When we to this, we usually want the method to simply return the value of the field. Such methods are called *getters*

### Associated functions
Functions within an `impl` block are called associated functions

We could define associated functions within an `impl` block that do not use `self` as a parameter, and thus is not a function

For example, with the same `Rectangle` struct as before,
```rust
impl Rectangle {
    fn square(size: u32) -> Self {
        Self {
            width: size,
            height: size,
        }
    }
}
```

Associated functions that are not methods are called with `::` instead of a dot
So it would be called like this:
```rust
let a = Rectangle::square(3)
```


### Multiple `impl` blocks
It is possible to have multiple `impl` blocks for a single `struct`