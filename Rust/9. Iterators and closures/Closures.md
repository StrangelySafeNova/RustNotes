## Definitions
```Book
Rust’s closures are anonymous functions you can save in a variable or pass as arguments to other functions. You can create the closure in one place and then call the closure elsewhere to evaluate it in a different context. Unlike functions, closures can capture values from the scope in which they’re defined.
```

**The biggest advantage of closures is that they can capture the environment around them i.e. take in local variables**

They allow the code to become clearer:
```rust
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

As you can notice, type annotation is optional, as usually Mr. Compiler can infer what type the parameters and return value are.

## References and ownership
Closures can capture their environment in the same 3 ways functions can:
- Borrowing immutably
- Borrowing mutably
- Taking ownership

Ex. borrowing immutably:
```rust
fn main() {
    let list = vec![1, 2, 3];
    println!("Before defining closure: {list:?}");

    let only_borrows = || println!("From closure: {list:?}");

    println!("Before calling closure: {list:?}");
    only_borrows();
    println!("After calling closure: {list:?}");
}
```
```console
Before defining closure: [1, 2, 3]
Before calling closure: [1, 2, 3]
From closure: [1, 2, 3]
After calling closure: [1, 2, 3]
```

Ex. borrowing mutably:
```rust
fn main() {
    let mut list = vec![1, 2, 3];
    println!("Before defining closure: {list:?}");
	
    let mut borrows_mutably = || list.push(7);
	
    borrows_mutably();
    println!("After calling closure: {list:?}");
}
```
```console
Before defining closure: [1, 2, 3]
After calling closure: [1, 2, 3, 7]
```
note that it is impossible to print while doing the mutable borrow, as that would require an immutable reference (see [[References]])


To force the closure to take ownership (even though it does not need to), use the `move` keyword (this is useful while [[12. Concurrency|multithreading]])
```rust
use std::thread;

fn main() {
    let list = vec![1, 2, 3];
    println!("Before defining closure: {list:?}");
	
    thread::spawn(move || println!("From thread: {list:?}"))
        .join()
        .unwrap();
}
```
Here, since the secondary thread might finish after the main thread, the main thread might drop the `list` [[Vec<T>|vector]] before the secondary thread manages to use it, resulting an error. For this reason, Mr. Compiler requires you to move the ownership to the secondary thread.

## `Fn` traits


`FnOnce` => taking ownership
`FnMut` => borrowing mutably
`Fn` => borrowing immutably

From the book:
1. `FnOnce` applies to closures that can be called once. All closures implement at least this trait, because all closures can be called. A closure that moves captured values out of its body will only implement `FnOnce` and none of the other `Fn` traits, because it can only be called once.
2. `FnMut` applies to closures that don’t move captured values out of their body, but that might mutate the captured values. These closures can be called more than once.
3. `Fn` applies to closures that don’t move captured values out of their body and that don’t mutate captured values, as well as closures that capture nothing from their environment. These closures can be called more than once without mutating their environment, which is important in cases such as calling a closure multiple times concurrently.

Let's take this example from the rust library:
```rust
impl<T> Option<T> {
    pub fn unwrap_or_else<F>(self, f: F) -> T
    where
        F: FnOnce() -> T
    {
        match self {
            Some(x) => x,
            None => f(),
        }
    }
}
```

(`where` notation is in [[Traits#Where clauses for clearer traits]])
Note: some functions, such as this example, take closures as arguments

Here, the parameter `f` has a [[Generic Data Types|generic data type]] that must implement `FnOnce` and must return `T`, in other words, the parameter must be able to be called at least once, and must return `T`


The following does not compile:
```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let mut list = [
        Rectangle { width: 10, height: 1 },
        Rectangle { width: 3, height: 5 },
        Rectangle { width: 7, height: 12 },
    ];

    let mut sort_operations = vec![];
    let value = String::from("closure called");

    list.sort_by_key(|r| {
        sort_operations.push(value);
        r.width
    });
    println!("{list:#?}");
}
```
Why? Because the [[1. Ownership|ownership]] of `value` is transferred to `sort_operations` when `push` is called, and therefore dropped after `push` is done -- this means the closure can only be called once, but not more (implementing the `FnOnce` trait)

To fix this:
```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let mut list = [
        Rectangle { width: 10, height: 1 },
        Rectangle { width: 3, height: 5 },
        Rectangle { width: 7, height: 12 },
    ];

    let mut num_sort_operations = 0;
    list.sort_by_key(|r| {
        num_sort_operations += 1;
        r.width
    });
    println!("{list:#?}, sorted in {num_sort_operations} operations");
}
```
Here, neither the closure, nor the `num_sort_operation` need -- or does -- take ownership of the any variable. The type is therefore `FnMut` (i think)