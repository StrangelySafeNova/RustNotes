By [[Traits#Implementing trait on a type|implementing]] the `Drop` trait, it is possible to run code when a [[Variables|variable]] goes out of scope

The `Drop` function takes a [[Mutability|mutable reference]] to self

For example:
```rust
struct CustomSmartPointer {
    data: String,
}

impl Drop for CustomSmartPointer {
    fn drop(&mut self) {
        println!("Dropping CustomSmartPointer with data `{}`!", self.data);
    }
}

fn main() {
    let c = CustomSmartPointer {
        data: String::from("my stuff"),
    };
    let d = CustomSmartPointer {
        data: String::from("other stuff"),
    };
    println!("CustomSmartPointers created.");
}
```
```console
CustomSmartPointers created.
Dropping CustomSmartPointer with data `other stuff`!
Dropping CustomSmartPointer with data `my stuff`!
```

## Dropping early

It is not possible to call the `.drop()` function on a [[Generic Data Types|type]], even if it implements the `drop` [[Traits|trait]]
Instead, we must use `std::mem::drop`

```rust
use std::mem::drop; // I assume this is necessary

fn main() {
    let c = CustomSmartPointer {
        data: String::from("some data"),
    };
    println!("CustomSmartPointer created.");
    drop(c);
    println!("CustomSmartPointer dropped before the end of main.");
}
```

