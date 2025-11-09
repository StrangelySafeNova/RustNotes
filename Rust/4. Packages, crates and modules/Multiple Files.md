Consider these files:

src/lib.rs
```rust
mod front_of_house;

pub use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}
```

src/front_of_house.rs
```rust
pub mod hosting {
    pub fn add_to_waitlist() {}
}
```

You only need to load a file *once* in the [[Modules control scope and privacy#Path for referring to an item in the module tree|module tree]], other files in the project should refer to the loaded file's code with a path to where it was declared

To subdivise further:
src/front_of_house.rs
```rust
pub mod hosting;
```

src/front_of_house/hosting.rs
```rust
pub fn add_to_waitlist() {}
```