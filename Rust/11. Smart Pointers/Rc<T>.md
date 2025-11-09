(*reference counting*)

From the book:
Imagine `Rc<T>` as a TV in a family room. When one person enters to watch TV, they turn it on. Others can come into the room and watch the TV. When the last person leaves the room, they turn off the TV because it’s no longer being used. If someone turns off the TV while others are still watching it, there would be uproar from the remaining TV watchers!

For [[12. Concurrency|multithreading]], use [[Shared state concurrency#`Arc<T>`|Arc<T>]]
## Sharing data

The following will not compile:
```rust
enum List {
    Cons(i32, Box<List>),
    Nil,
}

use crate::List::{Cons, Nil};

fn main() {
    let a = Cons(5, Box::new(Cons(10, Box::new(Nil))));
    let b = Cons(3, Box::new(a));
    let c = Cons(4, Box::new(a));
}
```
Since we try to use `a` twice, even though `a` is dropped after the `Box::new(a)` call

To remedy this, we might want to use `Rc`, like so:
```rust
enum List {
    Cons(i32, Rc<List>),
    Nil,
}

use crate::List::{Cons, Nil};
use std::rc::Rc;

fn main() {
    let a = Rc::new(Cons(5, Rc::new(Cons(10, Rc::new(Nil)))));
    let b = Cons(3, Rc::clone(&a));
    let c = Cons(4, Rc::clone(&a));
}
```

Whenever we call `Rc::clone(&ref)` (`&ref` being an [[References|immutable reference]]), we add an "owner" to the specified `Rc` [[11. Smart Pointers|smart pointer]]

Contrary to the `.clone()` method, `Rc::clone(&ref)` does not create a copy of the value itself, rather it adds a count to the `Rc` -- which is usually much faster

## Cloning `Rc` increases reference count

```rust
fn main() {
    let a = Rc::new(Cons(5, Rc::new(Cons(10, Rc::new(Nil)))));
    println!("count after creating a = {}", Rc::strong_count(&a));
    let b = Cons(3, Rc::clone(&a));
    println!("count after creating b = {}", Rc::strong_count(&a));
    {
        let c = Cons(4, Rc::clone(&a));
        println!("count after creating c = {}", Rc::strong_count(&a));
    }
    println!("count after c goes out of scope = {}", Rc::strong_count(&a));
}
```
```console
count after creating a = 1
count after creating b = 2
count after creating c = 3
count after c goes out of scope = 2
```

We use `strong_count`, since `Rc` can also have a `weak_count` ([[Ermm bae, there's a mem leak|memory leak with Rc and RefCell]])

When an `Rc`'s `strong_count` reaches `0`, it gets dropped.

While having several "owners" that are allowed to read a data is useful, it may be useful to have multiple "owners" that can *mutate* the value, this is where [[RefCell<T>]] comes in