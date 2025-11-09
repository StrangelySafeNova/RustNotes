Using the `use` keyword makes it much more efficient to repeatedly use a [[Modules control scope and privacy|modules]]
```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}
```

With `use crate::front_of_house::hosting;`, we only need to write `hosting::add_to_waitlist();` instead of `crate::front_of_house::hosting::add_to_waitlist();`
Be warned that it still checks for [[Modules control scope and privacy#`pub` with 3. Enums & pattern matching enums and 2. Structs and structure related data structs|privacy]]

### Scope
The `use` is only valid within its scope, it does not affect sub or pre scopes
The following does not compile:
```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

use crate::front_of_house::hosting;

mod customer {
    pub fn eat_at_restaurant() {
        hosting::add_to_waitlist();
    }
}
```
Since now `eat_at_restaurant()` is in another scope, it cannot use the `use` of the previous scope

### Idiomatic
While it is possible to do `use crate::front_of_house::hosting::add_to_waitlist;` and then do `add_to_waitlist();` instead of `use crate::front_of_house::hosting` and then `hosting::add_to_waitlist();`, the latter makes it much more clear that the function is not locally defined

For [[2. Structs and structure related data|structs]], [[3. Enums & pattern matching|enums]], and other items, however, the full path is specified
We would do this:
```rust
use std::collections::HashMap;

fn main() {
    let mut map = HashMap::new();
    map.insert(1, 2);
}
```
not this:
```rust
use std::collections;

fn main() {
    let mut map = collections::HashMap::new();
    map.insert(1, 2);
}
```

The only exception is if two of those have the same word


### Alias with `as`
When using `use`, it is possible to give the element an alias, with `as`.
This can solve the issue just above
```rust
use std::fmt::Result;
use std::io::Result as IoResult;

fn function1() -> Result {
    // --snip--
}

fn function2() -> IoResult<()> {
    // --snip--
}
```


### Re-exporting
Re-exporting is done with `pub use`, it makes it as if the function was defined there

This makes it available everywhere in the file, instead of only the same scope


### External packages
In `Cargo.toml`:
```toml
# -- snip -- #

[dependencies]
# -- external modules -- #
```

Then, in any file:
```rust
use rand::Rng;
```
To use `Rng`

### Nested path for `use`
Consider the following
```rust
// --snip--
use std::cmp::Ordering;
use std::io;
// --snip--
```

Since the both use the standard library (`std`), we can write the above as:
```rust
// --snip--
use std::{cmp::Ordering, io};
// --snip--
```

Similarly, using the `self` keyword allows us to use the library itself, for example:
```rust
use std::io;
use std::io::Write;
```
Can be written as:
```rust
use std::io::{self, Write};
```


It is also possible to use the `*` wildcard:
```rust
use std::collections::*;
```