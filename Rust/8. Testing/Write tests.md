Tests are usually made with functions with the `test` attribute, to add the `test` attribute to a function, simply add `#[test]` on the line just above the function declaration
Like so:
```rust
pub fn add(left: usize, right: usize) -> usize {
    left + right
}

#[cfg(test)]
mod tests {
    use super::*;
	
    #[test]
    fn it_works() {
        let result = add(2, 2);
        assert_eq!(result, 4);
    }
}
```
```console
$ cargo test
   Compiling adder v0.1.0 (file:///projects/adder)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.57s
     Running unittests src/lib.rs (target/debug/deps/adder-92948b65e88960b4)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests adder

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```
We can do a test with the `cargo test` command

We can manually fail a test with the `panic!` macro


### `assert!` macro
The `assert!` macro makes the test pass if the value is `true`, and calls `panic!` if it is `false`
This is very useful when the return of a function is a [[Booleans|bool]]
```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}

#[cfg(test)]
mod tests {
    use super::*;
	
    #[test]
    fn larger_can_hold_smaller() {
        let larger = Rectangle {
            width: 8,
            height: 7,
        };
        let smaller = Rectangle {
            width: 5,
            height: 1,
        };
		
        assert!(larger.can_hold(&smaller));
    }
	
    #[test]
    fn smaller_cannot_hold_larger() {
        let larger = Rectangle {
            width: 8,
            height: 7,
        };
        let smaller = Rectangle {
            width: 5,
            height: 1,
        };
		
        assert!(!smaller.can_hold(&larger));
    }
}
```

Note that `use super::*;` is to include `Rectangle` and its implementation, following the same [[Modules control scope and privacy#`super`|standard]] as here.


### Equality testing with `assert_eq!` and `assert_ne!`
These are like `assert!`, but instead take 2 arguments, and verify whether they are equal (`assert_eq!`) or not equal (`assert_ne!`).

Use this instead of `assert!` whenever possible, since `assert_eq!` and `assert_ne!` print both value when they [[Unrecoverable errors|panic!]]

For example,
```rust
pub fn add_two(a: usize) -> usize {
    a + 3
}

#[cfg(test)]
mod tests {
    use super::*;
	
    #[test]
    fn it_adds_two() {
        let result = add_two(2);
        assert_eq!(result, 4);
    }
}
```
```console
$ cargo test
   Compiling adder v0.1.0 (file:///projects/adder)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.61s
     Running unittests src/lib.rs (target/debug/deps/adder-92948b65e88960b4)

running 1 test
test tests::it_adds_two ... FAILED

failures:

---- tests::it_adds_two stdout ----
thread 'tests::it_adds_two' panicked at src/lib.rs:12:9:
assertion `left == right` failed
  left: 5
 right: 4
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace


failures:
    tests::it_adds_two

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

error: test failed, to rerun pass `--lib`
```
Note that, under the hood, `assert_eq!` and `assert_ne!` use `==` and `!=`, and prints the values using debug formatting.
Therefore, all values passed in these must have both the `PartialEq` and `Debug` traits (this is included in the majority of the standard library and can usually be added with `#[derive(PartialEq, Debug)]` above the definition of custom types, such as [[2. Structs and structure related data|structs]] and [[3. Enums & pattern matching|enums]])

### Custom failure messages
Can be done with all 3 asserts

```rust
pub fn greeting(name: &str) -> String {
    format!("Hello {name}!")
}

#[cfg(test)]
mod tests {
    use super::*;
	
    #[test]
    fn greeting_contains_name() {
        let result = greeting("Carol");
        assert!(
            result.contains("Carol"),
            "Greeting did not contain name, value was `{result}`"
        );
    }
}
```

If the program were to fail, ex.
```rust
pub fn greeting(name: &str) -> String {
    String::from("Hello!")
}
```
```console
$ cargo test
   Compiling greeter v0.1.0 (file:///projects/greeter)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.93s
     Running unittests src/lib.rs (target/debug/deps/greeter-170b942eb5bf5e3a)

running 1 test
test tests::greeting_contains_name ... FAILED

failures:

---- tests::greeting_contains_name stdout ----
thread 'tests::greeting_contains_name' panicked at src/lib.rs:12:9:
Greeting did not contain name, value was `Hello!`
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace


failures:
    tests::greeting_contains_name

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

error: test failed, to rerun pass `--lib`
```
We now get the custom message (yes, it's there, just search a bit for it)


### Checking if code panics when it should
Use `should_panic!` attribute
```rust
pub struct Guess {
    value: i32,
}

impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 || value > 100 {
            panic!("Guess value must be between 1 and 100, got {value}.");
        }
		
        Guess { value }
    }
}

#[cfg(test)]
mod tests {
    use super::*;
	
    #[test]
    #[should_panic]
    fn greater_than_100() {
        Guess::new(200);
    }
}
```
Note that this can be imprecise, since the test will pass if anything makes the function panic

To remedy this, use the `expect` thingy
```rust
impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 {
            panic!(
                "Guess value must be greater than or equal to 1, got {value}."
            );
        } else if value > 100 {
            panic!(
                "Guess value must be less than or equal to 100, got {value}."
            );
        }

        Guess { value }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    #[should_panic(expected = "less than or equal to 100")]
    fn greater_than_100() {
        Guess::new(200);
    }
}
```
This passes, since `"less than or equal to 100"` is a substring of the panic message, `"Guess value must be less than or equal to 100, got 200."`

### [[Recoverable errors|Result enum]]
The very first test can also be written as:
```rust
    #[test]
    fn it_works() -> Result<(), String> {
        let result = add(2, 2);
		
        if result == 4 {
            Ok(())
        } else {
            Err(String::from("two plus two does not equal four"))
        }
    }
```
This allows us to use the `?` operator inside a test ([[Recoverable errors#Shortcut at propagating errors `?` operator|here]]) which is convenient if we want a test to fail as soon as an `Err` is created
However, do not use the `?` operator to assert that the operation returns a `Err` variant, instead use `assert!(value.is_err())`
Also, you cannot use `#[should_panic]` if the return value is a `Result` enum