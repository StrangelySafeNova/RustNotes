Using threads allows us to run code simultaneously, but it requires careful planning as it can lead to several different bugs and errors :
- Race conditions, where threads are accessing data or resources in an inconsistent order
- Deadlocks, where two threads are waiting for each other, preventing both threads from continuing
- Bugs that happen only in certain situations and are hard to reproduce and fix reliably


## Creating a new thread

To create a new thread we use `thread::spawn` and pass in a [[Closures|closure]] as an argument.

```rust
use std::thread;
use std::time::Duration;

fn main() {
    thread::spawn(|| {
        for i in 1..10 {
            println!("hi number {i} from the spawned thread!");
            thread::sleep(Duration::from_millis(1));
        }
    });

    for i in 1..5 {
        println!("hi number {i} from the main thread!");
        thread::sleep(Duration::from_millis(1));
    }
}
```
Output can look like this:
```console
hi number 1 from the main thread!
hi number 1 from the spawned thread!
hi number 2 from the main thread!
hi number 2 from the spawned thread!
hi number 3 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the main thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
```

**Important**: note that when the main thread finishes, *all other threads are shut down, regardless whether they finished or not*

## Waiting for a thread to end

We can solve the problem of the program ending threads prematurely by waiting for a thread to finish.

To do this, we can simply create a variable have its value be the thread, it will return a `JoinHandle` type.
This type, when the `.join()` method is used on it, will make the current thread wait until it is finished

Ex.
```rust
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        for i in 1..10 {
            println!("hi number {i} from the spawned thread!");
            thread::sleep(Duration::from_millis(1));
        }
    });

    for i in 1..5 {
        println!("hi number {i} from the main thread!");
        thread::sleep(Duration::from_millis(1));
    }

    handle.join().unwrap();
}
```
Output can look like:
```console
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 1 from the spawned thread!
hi number 3 from the main thread!
hi number 2 from the spawned thread!
hi number 4 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
```


## Using `move` closures

Using [[Closures#References and ownership|move]] allows us to take [[1. Ownership|ownership]] of local variables and move them to a new thread.

For example, the following will not compile
```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(|| {
        println!("Here's a vector: {v:?}");
    });

    handle.join().unwrap();
}
```
Rust, if necessary, *can infer that it can take a reference* however, it will refuse to compile, since it does not know if the reference will still be valid when it uses it

To move,
```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(move || {
        println!("Here's a vector: {v:?}");
    });

    handle.join().unwrap();
}
```
Note that, **now, `v` cannot be used in the main thread, since it has been moved to a secondary thread**

