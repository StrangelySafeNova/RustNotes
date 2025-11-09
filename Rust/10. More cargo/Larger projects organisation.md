A *workspace* is a `set of packages that share the same Cargo.lock file and output directory` a larger project will usually be a big workspace with a lot of smaller "projects"

An example:
```text
add/
├── Cargo.lock
├── Cargo.toml
├── add_one/
│   ├── Cargo.toml
│   └── src/
│       └── lib.rs
├── adder/
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
└── target/
```
Here we have a `add` workspace, this workspace contains sub projects (`adder` and `add_one`)

By default, rust does not make different sub projects codependent on each other, therefore, we must precise which sub projects have a dependency on which other sub projects,

For example, to make `adder` dependent on `add_one`, add the following to the `Cargo.toml` file
```toml
[dependencies]
add_one = { path = "../add_one" }
```

## Compiling and running a workspace

To compile, run `cargo build` **in the workspace's root directory**

To run, do `cargo run`

To run a specific sub project, run `cargo run -p NAME` where `NAME` is the name of the sub project

## External dependencies
As there is only one `Cargo.lock` file, all dependencies will have the same version, preventing conflict