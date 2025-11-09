Implementing the `Deref` trait allows us to customise the `*` deref behavior

## Following the pointer to the value
```rust
fn main() {
    let x = 5;
    let y = &x;

    assert_eq!(5, x);
    assert_eq!(5, *y);
}
```

To compare `y` to an actual value, we must follow it to the value it points to, this is done with `*`

## Using [[Box<T>]] like a reference

It is possible to use `Box<T>`
```rust
fn main() {
    let x = 5;
    let y = Box::new(x);

    assert_eq!(5, x);
    assert_eq!(5, *y);
}
```

The difference here is we used a [[11. Smart Pointers|smart pointer]]

## Custom smart pointer

This is a custom [[2. Structs and structure related data#Tuple struct|tuple struct]]
```rust
struct MyBox<T>(T);

impl<T> MyBox<T> {
    fn new(x: T) -> MyBox<T> {
        MyBox(x)
    }
}
```

This cannot be deref-ed, since it does not implement the trait

### Implementing `deref`

```rust
use std::ops::Deref;

impl<T> Deref for MyBox<T> {
    type Target = T;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}
```

`type Target = T;` defines the [[Associated type]] for the parameter to use.

We [[Methods|implement]] the `deref` [[Traits|trait]] to our custom `MyBox` struct. The `&self.0` simply takes the first element of a [[Tuple|tuple]], here `MyBox` (remember it is a [[2. Structs and structure related data#Tuple struct|tuple struct]])
Notice that we return a reference to the value that is to be dereferenced, not the actual value (this is because if it was not a reference, the [[1. Ownership|ownership]] would be moved out of `self`)

It is now possible to dereference:
```rust
fn main() {
    let x = 5;
    let y = MyBox::new(x);
	
    assert_eq!(5, x);
    assert_eq!(5, *y);
}
```
This compiles.

**Note**: under the hood, Rust actually runs 
```rust
*(y.deref())
```
which is why we must have a dereference method


## Implicit deref coercions

A *deref coercion* converts a reference to a type that implements the `Deref` trait into a reference to another type
Rust automatically does deref coercion on arguments to functions and methods

This works:
```rust
fn hello(name: &str) {
    println!("Hello, {name}!");
}

fn main() {
    let m = MyBox::new(String::from("Rust"));
    hello(&m);
}
```

Without deref coercion, the `main` function would have to be this
```rust
fn main() {
    let m = MyBox::new(String::from("Rust"));
    hello(&(*m)[..]);
}
```
The `*` turns `MyBox<String>` into a `String`, the `[..]` takes a [[Slice type|slice]] (the entire `String`, here) of the [[String]] and turns it into a [[String literal|string literal]], and the `&` makes it a reference, needed for the argument

Note: Rust will make as many deref coercion as needed to get the necessary type on an argument. It will also do so at compile time, ***deref coercion* does not, therefore, impact runtime performance**

## DerefMut

Similarly to how a `Deref` trait will "automize" the `*` usage for immutable reference, implementing the `DerefMut` trait will make Rust automatically use `*` for mutable reference

Book link for `DerefMut`: file:///home/nova/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/share/doc/rust/html/book/ch15-02-deref.html#how-deref-coercion-interacts-with-mutability
