Boxes (`Box<T>`) are the most basic type of [[11. Smart Pointers|smart pointers]], the simply allow you to move a value from the [[Stack and heap#Stack|stack]] to the [[Stack and heap#Heap|heap]], and leave a pointer on the [[Stack and heap#Stack|stack]]

Boxes are usually used in these scenarios:
- You have a type whose size can't be known at compile time, but want to use it in a context that requires fix-sized data
- You have a large amount of data whose ownership must change, but you want to make sure the data is not copied in the process
- You want to own a value, but only care about a [[Traits|trait]] a [[-1. Data Types|type]] has, rather than the [[-1. Data Types|type]] itself


## Syntax

A box is declared like so:
```rust
fn main() {
    let b = Box::new(5);
    println!("b = {b}");
}
```
```Console
b = 5
```

In this example, the box is not very useful, but the principle is that the `i32`, which is usually stored in the stack, will be stacked in the heap. When `b` goes out of scope, the memory will be deallocated from the heap

## Recursive types

Consider the following:
```rust
enum List {
    Cons(i32, List),
    Nil,
}

use crate::List::{Cons, Nil};

fn main() {
    let list = Cons(1, Cons(2, Cons(3, Nil)));
}
```

Here, rust panics, since it wants to give enough space to `List` for it to exist at its maximum value, however, trying to determine this space is an infinite loop.
![An infinite Cons list](file:///home/nova/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/share/doc/rust/html/book/img/trpl15-01.svg)

To fix this, we can use `Box<T>`
```rust
enum List {
    Cons(i32, Box<List>),
    Nil,
}

use crate::List::{Cons, Nil};

fn main() {
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
}
```

Here, rust does not panic, since it knows the maximum size of `List` -- indeed, a pointer is a fixed size (`usize`), therefore **the size of any one element is, in this case, `i32` and `usize`** the `usize` may point to another `List` enum, but that is another element.
![A finite Cons list](file:///home/nova/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/share/doc/rust/html/book/img/trpl15-02.svg)

