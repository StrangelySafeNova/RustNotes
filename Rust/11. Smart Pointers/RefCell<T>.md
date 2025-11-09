From the book:
*Interior mutability* is a design pattern in Rust that allows you to mutate data even when there are immutable references to that data

This is normally not allowed by the [[1. Ownership|ownership]]'s rules
The pattern uses [[Unsafe rust|unsafe code]] to work (this indicates Mr. Compiler that we are manually checking the compile rules)

When using this, we must make sure that we can enforce the rules at runtime

For [[12. Concurrency|multithreading]], use [[Shared state concurrency#`Mutex<T>`|Mutex<T>]]

## Borrowing rules enforced at runtime

Unlike [[Rc<T>]], `RefCell<T>` can only represent a single ownership -- what, then, makes it different from [[Box<T>]]?

These are the rules from [[1. Ownership|ownership]]:
- There can only be one mutable reference, or any number of immutable reference
- Reference must always be valid 

The difference is that, with `Box<T>`, these rules are enforced at compile time (breaking them results in a compiler error), with `RefCell<T>`, these rules are enforced at runtime (breaking them results in a runtime [[Don't panic!|panic]]).

The advantage is that a perfectly fine and safely working program may be rejected for having a technically not safe code at compile time

(Note that, again, `RefCell<T>` is limited to single-threaded programs, [[12. Concurrency]])

## Interior mutability

This does not compile:
```rust
fn main() {
    let x = 5;
    let y = &mut x;
}
```
Since `x` is declared as immutable

**`RefCell<T>` does not allow us to bypass these rules completely, they will still be checked at compile time**

### Use case for interior mutability: mock objects

Programmers will use what is called a *test double*, which is when you create a type that is only used to test whether a certain function or method or other behaves correctly with said type

A *mock object* is a special type of test double that records what happens during a test

In a situation where we wish to take a value and move it to a mock object (to do our test), but the method where we wish this to happen takes an [[1. Ownership|immutable reference]], we can use a `RefCell<T>` to move it regardless

To call a mutable borrow (wherever it is), we can call the `.borrow_mut()` method
To call an immutable borrow, we can call the `.borrow()` method

Ex:
```rust
pub trait Messenger {
    fn send(&self, msg: &str);
}

pub struct LimitTracker<'a, T: Messenger> {
    messenger: &'a T,
    value: usize,
    max: usize,
}
j
impl<'a, T> LimitTracker<'a, T>
where
    T: Messenger,
{
    pub fn new(messenger: &'a T, max: usize) -> LimitTracker<'a, T> {
        LimitTracker {
            messenger,
            value: 0,
            max,
        }
    }
	
    pub fn set_value(&mut self, value: usize) {
        self.value = value;
		
        let percentage_of_max = self.value as f64 / self.max as f64;
		
        if percentage_of_max >= 1.0 {
            self.messenger.send("Error: You are over your quota!");
        } else if percentage_of_max >= 0.9 {
            self.messenger
                .send("Urgent warning: You've used up over 90% of your quota!");
        } else if percentage_of_max >= 0.75 {
            self.messenger
                .send("Warning: You've used up over 75% of your quota!");
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::cell::RefCell;
	
    struct MockMessenger {
        sent_messages: RefCell<Vec<String>>,
    }
	
    impl MockMessenger {
        fn new() -> MockMessenger {
            MockMessenger {
                sent_messages: RefCell::new(vec![]),
            }
        }
    }
	
    impl Messenger for MockMessenger {
        fn send(&self, message: &str) {
            self.sent_messages.borrow_mut().push(String::from(message));
        }
    }
	
    #[test]
    fn it_sends_an_over_75_percent_warning_message() {
        let mock_messenger = MockMessenger::new();
        let mut limit_tracker = LimitTracker::new(&mock_messenger, 100);
		
        limit_tracker.set_value(80);
        assert_eq!(mock_messenger.sent_messages.borrow().len(), 1);
    }
}
```


## Combining `RefCell<T>` and [[Rc<T>]]

By combining both of these [[11. Smart Pointers|smart pointers]], it is possible to have several mutable borrows at the same time!

Here is an example
```rust
#[derive(Debug)]
enum List {
    Cons(Rc<RefCell<i32>>, Rc<List>),
    Nil,
}

use crate::List::{Cons, Nil};
use std::cell::RefCell;
use std::rc::Rc;

fn main() {
    let value = Rc::new(RefCell::new(5));
	
    let a = Rc::new(Cons(Rc::clone(&value), Rc::new(Nil)));
	
    let b = Cons(Rc::new(RefCell::new(3)), Rc::clone(&a));
    let c = Cons(Rc::new(RefCell::new(4)), Rc::clone(&a));
	
    *value.borrow_mut() += 10;
	
    println!("a after = {a:?}");
    println!("b after = {b:?}");
    println!("c after = {c:?}");
}
```
