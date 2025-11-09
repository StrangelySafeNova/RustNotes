## Mutexes
Mutex (*mutual exclusion*) is when you only allow a single thread at a time to use the data. When the thread wants to modify the data it requests the *lock* of the mutex. The lock is the way the mutex only allows a single thread to change the data

They can be difficult to use because of 2 things:
- You need to attempt to get the lock before using the data
- When you're done, you need to unlock the data

This makes it very hard to manage... without rust's type system

### `Mutex<T>`

```rust
fn main() {
    let m = Mutex::new(5);

    {
        let mut num = m.lock().unwrap();
        *num = 6;
    }

    println!("m = {m:?}");
}
```

We call `.lock()` to take the lock (note that this would return and [[6. Error handling|error]])

Note that we cannot use m as-is, since its type is `Mutex<T>`, when we unwrap it we get a [[11. Smart Pointers|smart pointer]], called `MutexGuard`, wrapped in `LockResult`
We use `unwrap` to deal with `LockResult`, then we [[Dereferencing|dereference]] it to deal with the pointer

When `MutexGuard` gets [[Drop|dropped]], it automatically releases the lock 

### Mutex with multiple [[Threads|threads]]

```rust
use std::sync::Mutex;
use std::thread;

fn main() {
    let counter = Mutex::new(0);
    let mut handles = vec![];

    for _ in 0..10 {
        let handle = thread::spawn(move || {
            let mut num = counter.lock().unwrap();

            *num += 1;
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("Result: {}", *counter.lock().unwrap());
}
```
This will NOT compile. This is because we try to move the ownership to multiple threads simultaneously with [[Closures#References and ownership|move]])
Using [[Rc<T>]] does not work in [[12. Concurrency|multithreading]]

## `Arc<T>`

Stands for `atomic reference counting` for more info on [[Atomics|atomics]] : file:///home/nova/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/share/doc/rust/html/std/sync/atomic/index.html

[[Atomics]] are like [[-1. Data Types|primitive data types]], but they are safe to use in a multithreading environment

`Arc<T>` is like `Rc<T>`, but multithreading safe
We can thus fix our program like so:
```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            let mut num = counter.lock().unwrap();

            *num += 1;
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("Result: {}", *counter.lock().unwrap());
}
```

We use `Arc<T>` like `Rc<T>` by creating it, then making clones of it


## [[RefCell<T>]] and `Mutex<T>`, and [[Rc<T>]] and `Arc<T>`

Notice that `Mutex<T>` allowed us to mutate `counter` even though the value is not mutable

While `RefCell<T>` and `Rc<T>` create risks of [[Ermm bae, there's a mem leak|mem leaks]], `Mutex<T>` and `Arc<T>` create risks of a *deadlock*, where 2 threads wait for each other and therefore nothing ever happens