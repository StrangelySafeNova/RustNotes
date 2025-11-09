# Cheat sheet

- **Start from the crate root**: When compiling a crate, the compiler first looks in the crate root file (usually _src/lib.rs_ for a library crate or _src/main.rs_ for a binary crate) for code to compile.
- **Declaring modules**: In the crate root file, you can declare new modules; say you declare a “garden” module with `mod garden;`. The compiler will look for the module’s code in these places:
    - Inline, within curly brackets that replace the semicolon following `mod garden`
    - In the file _src/garden.rs_
    - In the file _src/garden/mod.rs_
- **Declaring submodules**: In any file other than the crate root, you can declare submodules. For example, you might declare `mod vegetables;` in _src/garden.rs_. The compiler will look for the submodule’s code within the directory named for the parent module in these places:
    - Inline, directly following `mod vegetables`, within curly brackets instead of the semicolon
    - In the file _src/garden/vegetables.rs_
    - In the file _src/garden/vegetables/mod.rs_
- **Paths to code in modules**: Once a module is part of your crate, you can refer to code in that module from anywhere else in that same crate, as long as the privacy rules allow, using the path to the code. For example, an `Asparagus` type in the garden vegetables module would be found at `crate::garden::vegetables::Asparagus`.
- **Access**: a child can access the content of its parent by default, but a parent cannot access its child
- **Private vs. public**: Code within a module is private from its parent modules by default. To make a module public, declare it with `pub mod` instead of `mod`. To make items within a public module public as well, use `pub` before their declarations.
- **The `use` keyword**: Within a scope, the `use` keyword creates shortcuts to items to reduce repetition of long paths. In any scope that can refer to `crate::garden::vegetables::Asparagus`, you can create a shortcut with `use crate::garden::vegetables::Asparagus;` and from then on you only need to write `Asparagus` to make use of that type in the scope.

Cheat sheet project structure:
```text
backyard
├── Cargo.lock
├── Cargo.toml
└── src
    ├── garden
    │   └── vegetables.rs
    ├── garden.rs
    └── main.rs
```
main.rs
```rust
use crate::garden::vegetables::Asparagus;

pub mod garden;

fn main() {
    let plant = Asparagus {};
    println!("I'm growing {plant:?}!");
}
```

The `pub mod garden;` line tells the compiler to include what it finds in `/src/garden.rs` 

garden.rs
```rust
pub mod vegetables;
```

... Which then tells the compiler to look at `/src/garden/vegetable.rs`

vegetable.rs
```rust
#[derive(Debug)]
pub struct Asparagus {}
```



## Grouping in modules
Modules allow us to group related code, to make it easier to manage and maintain

Modules by default are *private*, meaning that they are not available for outside use (they are invalid outside scope)
It is possible to make modules *public*, which then allows us to use it externally. This must be specified explicitly

## Path for referring to an item in the module tree

Consider the following:
```rust
mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {}

        fn seat_at_table() {}
    }

    mod serving {
        fn take_order() {}

        fn serve_order() {}

        fn take_payment() {}
    }
}
```
Here, functions are inside the modules `hosting` and `serving`, however much more things can be inside, such as structs, enums, constants, and traits
To access a module, the file must be thought of like a filesystem path
```text
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

A path can take 2 forms:
- Absolute, starts with the literal `crate`
- Relative, starts from current module and uses `self`, `super`, or an identifier
You usually want to declare using the absolute path

Like so:
```rust
pub fn eat_at_restaurant() {
    // Absolute path
    crate::front_of_house::hosting::add_to_waitlist();

    // Relative path
    front_of_house::hosting::add_to_waitlist();
}
```
Note that this will not compile

This is because, even if it is in the same file, the module `front_of_house` is private

### Exposing path
It is done with the `pub` keyword

```rust
mod front_of_house {
    pub mod hosting {
        fn add_to_waitlist() {}
    }
}

pub fn eat_at_restaurant() {
    // Absolute path
    crate::front_of_house::hosting::add_to_waitlist();

    // Relative path
    front_of_house::hosting::add_to_waitlist();
}
```
If we do this, going from `mod hosting` to `pub mod hosting`, the program does not compile
Why? Because even though `hosting` is public, it cannot access the contents of its child (as per default), we therefore also must make `add_to_waitlist` public, like so:
```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

pub fn eat_at_restaurant() {
    // Absolute path
    crate::front_of_house::hosting::add_to_waitlist();

    // Relative path
    front_of_house::hosting::add_to_waitlist();
}
```
Now it works 

Notice that the parent module must not be public, meaning that **when you make a child public, all of its parent become subsequently public, but none of its children**


## `super`
Relative path starting with `super` is the same as a `cd` command starting with `..`
It allows us to go one file above the current module

```rust
fn deliver_order() {}

mod back_of_house {
    fn fix_incorrect_order() {
        cook_order();
        super::deliver_order();
    }

    fn cook_order() {}
}
```


## `pub` with [[3. Enums & pattern matching|enums]] and [[2. Structs and structure related data|structs]]

As mentioned above, making an element public will not make its children public, therefore **when making structs public, their elements do not become public**, it needs to be explicitly stated:
```rust
mod back_of_house {
    pub struct Breakfast {
        pub toast: String,
        seasonal_fruit: String,
    }

    impl Breakfast {
        pub fn summer(toast: &str) -> Breakfast {
            Breakfast {
                toast: String::from(toast),
                seasonal_fruit: String::from("peaches"),
            }
        }
    }
}

pub fn eat_at_restaurant() {
    // Order a breakfast in the summer with Rye toast
    let mut meal = back_of_house::Breakfast::summer("Rye");
    // Change our mind about what bread we'd like
    meal.toast = String::from("Wheat");
    println!("I'd like {} toast please", meal.toast);

    // The next line won't compile if we uncomment it; we're not allowed
    // to see or modify the seasonal fruit that comes with the meal
    // meal.seasonal_fruit = String::from("blueberries");
}
```
We can see that `toast` is public, but `seasonal_fruit` is not, therefore making it impossible to modify

However, **elements of enums are automatically public if the enum is public**