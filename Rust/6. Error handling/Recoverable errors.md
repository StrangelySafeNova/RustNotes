### Result enum
Recoverable errors are dealt with the `Result` enum
```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Any method or function that could potentially have an error will return a `Result`, whether it contains an error or not. To use the value the method/function, we need to deal with the potential error with a [[14. Patterns and Matching|match]]

For example:
```rust
use std::fs::File;

fn main() {
    let greeting_file_result = File::open("hello.txt");

    let greeting_file = match greeting_file_result {
        Ok(file) => file,
        Err(error) => panic!("Problem opening the file: {error:?}"),
    };
}
```

### Matching different types of errors
```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let greeting_file_result = File::open("hello.txt");

    let greeting_file = match greeting_file_result {
        Ok(file) => file,
        Err(error) => match error.kind() {
            ErrorKind::NotFound => match File::create("hello.txt") {
                Ok(fc) => fc,
                Err(e) => panic!("Problem creating the file: {e:?}"),
            },
            other_error => {
                panic!("Problem opening the file: {other_error:?}");
            }
        },
    };
}
```
Here, if the file cannot be opened simply because it is not created, we want to create it, otherwise, we want to know the error (ex. if we don't have the permission to view/create the file)
`ErrorKind` is part of the standard library, and lets us divide our errors by kind of errors

Another way to handle errors is to use [[Closures|closures]]

### Shortcuts with `unwrap` and `expect`
The `unwrap` method of `Result` unwraps (i.e. removes) the `Ok` if the return is `Ok`, and otherwise calls the `panic!` macro with the error message
```rust
use std::fs::File;

fn main() {
    let greeting_file = File::open("hello.txt").unwrap();
}
```
```text
thread 'main' panicked at src/main.rs:4:49:
called `Result::unwrap()` on an `Err` value: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

The `expect` method does the same thing as `unwrap`, but lets us choose the message shown on the `panic!` call
```rust
use std::fs::File;

fn main() {
    let greeting_file = File::open("hello.txt")
        .expect("hello.txt should be included in this project");
}
```
```text
thread 'main' panicked at src/main.rs:5:10:
hello.txt should be included in this project: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```


### Propagating errors
It is possible to return a function early if an error is detected, so that another one can handle the error. This is called *propagating* errors

It can easily be done by returning `Result<T, E>` instead of `T` :
```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let username_file_result = File::open("hello.txt");

    let mut username_file = match username_file_result {
        Ok(file) => file,
        Err(e) => return Err(e),
    };

    let mut username = String::new();

    match username_file.read_to_string(&mut username) {
        Ok(_) => Ok(username),
        Err(e) => Err(e),
    }
}
```


#### Shortcut at propagating errors : `?` operator
This is the same program as above, but using the `?` operator
```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let mut username_file = File::open("hello.txt")?;
    let mut username = String::new();
    username_file.read_to_string(&mut username)?;
    Ok(username)
}
```

The `?` makes the program continue if it receives `Ok(V)`, by returning `V`. If it receives `Err(e)`, however, it will immediately return `Err(e)`, which is also why we need to return manually `Ok(username)`

This can simplify the above function, since we do not need to handle the `match` cases individually:
```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let mut username = String::new();

    File::open("hello.txt")?.read_to_string(&mut username)?;

    Ok(username)
}
```

Here we have the `File::open` call that has its own `?` operator, making it automatically either return the function with the `Err<io::Error>` or return the wanted value and pass it to `read_to_string`

##### Where you can use the `?` operator

Any function that has the `Result` enum as a return value (the operation must also return the same type)

Any function that has the `Option` [[Option enum|enum]] as a return value (the operation must also return the same type)
```rust
fn last_char_of_first_line(text: &str) -> Option<char> {
    text.lines().next()?.chars().last()
}
```
Here, the function either returns `Some(v)` or `None`

While the `?` operator works for both `Result` and `Option`, it will not convert one to another automatically


### `main()` return value

`main()` can either return no value, or `Result<(), E>`
This is a legal program:
```rust
use std::error::Error;
use std::fs::File;

fn main() -> Result<(), Box<dyn Error>> {
    let greeting_file = File::open("hello.txt")?;

    Ok(())
}
```