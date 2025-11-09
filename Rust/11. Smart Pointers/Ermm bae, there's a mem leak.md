
Using [[RefCell<T>#Combining `RefCell<T>` and Rc<T>|RefCell<T> with Rc<T>]] can create memory leaks

Here is an example
```rust
use crate::List::{Cons, Nil};
use std::cell::RefCell;
use std::rc::Rc;

#[derive(Debug)]
enum List {
    Cons(i32, RefCell<Rc<List>>),
    Nil,
}

impl List {
    fn tail(&self) -> Option<&RefCell<Rc<List>>> {
        match self {
            Cons(_, item) => Some(item),
            Nil => None,
        }
    }
}

fn main() {
    let a = Rc::new(Cons(5, RefCell::new(Rc::new(Nil))));
	
    println!("a initial rc count = {}", Rc::strong_count(&a));
    println!("a next item = {:?}", a.tail());
	
    let b = Rc::new(Cons(10, RefCell::new(Rc::clone(&a))));
	
    println!("a rc count after b creation = {}", Rc::strong_count(&a));
    println!("b initial rc count = {}", Rc::strong_count(&b));
    println!("b next item = {:?}", b.tail());
	
    if let Some(link) = a.tail() {
        *link.borrow_mut() = Rc::clone(&b);
    }
	
    println!("b rc count after changing a = {}", Rc::strong_count(&b));
    println!("a rc count after changing a = {}", Rc::strong_count(&a));
	
    // Uncomment the next line to see that we have a cycle;
    // it will overflow the stack
    // println!("a next item = {:?}", a.tail());
}
```

Rust tries to print `a.tail`, but to print it it needs to print `&b`, but to print it it needs `&a`, creating an infinite cycle


## Weak [[Rc<T>]]

With `Rc<T>`, instead of creating a `strong_count` with `clone`, we can instead create a `Weak<T>`, this increases the `weak_count` the difference between `weak` and `strong` is that **the number of `weak_count` does not affect when the value is dropped** -- it is dropped when `strong_count` reaches `0`

Calling `Rc::downgrade` creates a `Weak<T>` from an `Rc` reference
Calling the `upgrade` method on a `Weak<T>` returns a `Option<Rc<T>>` -- `Some` if the value has not been dropped yet, successfully creating a new `strong` reference, and `None` if it has been dropped
