## Crates
A crate is the smallest amount of code rust can run

It can come in one of 2 forms:
#### Binary crate
A binary crate is an executable compiled by rust, it **must** contain a `main.rs` file
#### Library crate
A library crate does not have a `main.rs` file (instead, it has a `lib.rs` file) and does not compile into an executable. Library crates define functionality meant for

### Crate root
The crate root is the source file the compiler starts from



## Packages
Bundle of crates that make up a functionality, it contains a *Cargo.toml* file to describe how to build those crates
Even if there is no mention of `main.rs` in `Cargo.toml`, it is the source of a binary crate with the name of the project (a similar thing happens for library crates, but with `lib.rs`)
