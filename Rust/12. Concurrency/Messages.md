A channel is used to send a message from a thread to another (in a one-way direction). A channel has a transmitter and a receiver, if one of them ever goes out of scope, the channel is considered to be *closed*

The transmitter half sends the message, and the receiver receives it.

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let val = String::from("hi");
        tx.send(val).unwrap();
    });
	
    let received = rx.recv().unwrap();
    println!("Got: {received}");
}
```

We use `mpsc::channel()` to create, here, a transmitter `tx` and a receiver `rx`

`mpsc` stands for *multiple producers single consumer*, since a channel can have multiple transmitters, but only ever one receiver

```rust
thread::spawn(move || {
let val = String::from("hi");
tx.send(val).unwrap();
});
```
That the transmitting thread need to own the transmitter to transmit.
Sending something with a transmitter returns a [[Recoverable errors#Result enum|Result<T, E>]], and returns an error if the receiver has been dropped

```rust
let received = rx.recv().unwrap();
println!("Got: {received}");
```
The receiver has 2 very useful functions: `recv` and `try_recv`

For `recv` (receive), the function returns a `Result<T, E>`, it will receive an error if the transmitter closes without sending a message

The `try_recv` will not wait for a response, it will immediately give a `Result<T, E>`, returning either the message if there is one, or an error if there is none. This is useful when the thread needs to do something, and only needs to check occasionally if there is a message

## Channels and [[1. Ownership|ownership]]

The `send` method of a transmitter takes ownership of a variable to prevent it from going out of scope on another thread and then failing to use it in the initial thread.


## Sending multiple values
```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let vals = vec![
            String::from("hi"),
            String::from("from"),
            String::from("the"),
            String::from("thread"),
        ];

        for val in vals {
            tx.send(val).unwrap();
            thread::sleep(Duration::from_secs(1));
        }
    });

    for received in rx {
        println!("Got: {received}");
    }
}
```

We use here a for loop to receive the messages. **The for loop ends when the channel is closed**


## Creating multiple producers

```rust
    // --snip--

    let (tx, rx) = mpsc::channel();

    let tx1 = tx.clone();
    thread::spawn(move || {
        let vals = vec![
            String::from("hi"),
            String::from("from"),
            String::from("the"),
            String::from("thread"),
        ];

        for val in vals {
            tx1.send(val).unwrap();
            thread::sleep(Duration::from_secs(1));
        }
    });

    thread::spawn(move || {
        let vals = vec![
            String::from("more"),
            String::from("messages"),
            String::from("for"),
            String::from("you"),
        ];

        for val in vals {
            tx.send(val).unwrap();
            thread::sleep(Duration::from_secs(1));
        }
    });

    for received in rx {
        println!("Got: {received}");
    }

    // --snip--
```

To create another transmitter, we can simply clone the original one with the `.clone()` method
