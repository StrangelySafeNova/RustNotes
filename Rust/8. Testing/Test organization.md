Two kinds of tests:
- Unit tests: tests a single module at a time, small and focused
- Integration tests: external to the library, tests multiple modules at the same time, the tests are as a external trait would


## Unit tests
The notation is to give the test a `cfg(test)` attribute

### Tests modules and `#[cfg(test)]`
This tells rust to only do the tests if `cargo test` is run (not `cargo build`)
(cfg stands for configuration)


### Testing private functions
Rust allows you to test [[Modules control scope and privacy|private functions]]

The following will compile:
```rust
pub fn add_two(a: usize) -> usize {
    internal_adder(a, 2)
}

fn internal_adder(left: usize, right: usize) -> usize {
    left + right
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn internal() {
        let result = internal_adder(2, 2);
        assert_eq!(result, 4);
    }
}
```


## Integration tests
Considering the following code:
```text
adder
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    └── integration_test.rs
```

To test the `add_two` function in `lib.rs`, in `integration_test.rs` run :
```rust
use adder::add_two;

#[test]
fn it_adds_two() {
    let result = add_two(2);
    assert_eq!(result, 4);
}
```

Rust automatically detects the `tests` folder as tests, therefore there is no need to add `#[cfg(test)]`

So we can simply use `cargo test` to run our tests

Note that if there are unit tests, and any one of them fail, no integration test will be run

We can run only a specific test file with the following command:
```console
$ cargo test --test TEST_FILENAME
```
Where `TEST_FILENAME` is the name of the file we want to test

For example, 
```console
$ carfo test --test integration_test
```

### Submodules for integration tests

As projects grow bigger, tests may be expanded to multiple files, in such case, a central file to provide the individual tests files the necessary data is almost necessary
However, we do not want such test files to be taken into consideration when performing tests, cluttering space, therefore, we put them in a structure similar to this
```text
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    ├── common
    │   └── mod.rs
    └── integration_test.rs
```
Here, instead of having a `common.rs` file, we use `common` folder with the `mod.rs` file (not that this is the old notation to import [[Modules control scope and privacy#Cheat sheet|modules]])
We then put our setup in the `mod.rs` file.

Note that we can import things from the file as if it was a `common.rs` file.


### Binary crates
Note that a `tests` folder can **only be used in a project with a `lib.rs` file**
