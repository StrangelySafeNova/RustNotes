More detailed than [[Traits]]

# Placeholder types in traits definition
```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;
}
```
`type` allows us to have a placeholder type

The difference between a placeholder `type` and a [[Generic Data Types|generic data type]] is that, when we *implement* the trait with a placeholder `type`, we *must* say **which type it will be** i.e. we define a generic for the implementation of traits only, not for the usage

For example. if we want to implement the `Iterator` trait on a custom struct `Counter`, we must precise *what type the placeholder will be*
```rust
impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        // --snip--
```

If we used generic data types, we wouldn't precise what type the generic would be at the implementation, but rather when we use it.

# Default generic type parameter
When defining a [[Generic Data Types|generic data type]], it might be useful to have a default type

To do this, we use `Rhs` (`Right hand side`):
```rust
trait Add<Rhs=Self> {
    type Output;

    fn add(self, rhs: Rhs) -> Self::Output;
}
```
Here, the trait `Add` will default to the type `Self` (but can be manually changed)

Using default generic type parameter is usually useful in these cases:
- To extend a type without breaking existing code
- To allow customization in specific cases most users won’t need

# Calling methods with the same name
Consider this:
```rust
trait Pilot {
    fn fly(&self);
}

trait Wizard {
    fn fly(&self);
}

struct Human;

impl Pilot for Human {
    fn fly(&self) {
        println!("This is your captain speaking.");
    }
}

impl Wizard for Human {
    fn fly(&self) {
        println!("Up!");
    }
}

impl Human {
    fn fly(&self) {
        println!("*waving arms furiously*");
    }
}

fn main() {
    let person = Human;
    Pilot::fly(&person);  // to call the method from Pilot
    Wizard::fly(&person); // to call the method from Wizard
    person.fly();
}
```
```console
This is your captain speaking.
Up!
*waving arms furiously*
```

`person.fly()` will **default to the direct implementation**, here printing `*waving arms furiously*`

## What if there's more ambiguity
Like here
```rust
trait Animal {
    fn baby_name() -> String;
}

struct Dog;

impl Dog {
    fn baby_name() -> String {
        String::from("Spot")
    }
}

impl Animal for Dog {
    fn baby_name() -> String {
        String::from("puppy")
    }
}

fn main() {
    println!("A baby dog is called a {}", Dog::baby_name());
}
```
If we want to print `A baby dog is called a puppy`, we can't call `Animal::baby_name()` as rust does not know which implementation to run (as there are no `self` parameters to the function)

To fix this, we specify which one we want with the `as` keyword:
```rust
fn main() {
    println!("A baby dog is called a {}", <Dog as Animal>::baby_name());
}
```

## Full syntax
To call a function with no ambiguity is done like this:
```rust
<Type as Trait>::function(receiver_if_method, next_arg, ...);
```
Note that, if the function is not a method, there is no `reciever`, as there is no `self` parameter

# Supertraits
A trait that requires another trait to be already implemented to itself be implemented is called a *supertrait*

Ex:
```rust
use std::fmt;

trait OutlinePrint: fmt::Display {
    fn outline_print(&self) {
		// code
	}
}
```
Here the supertrait `OutlinePrint` requires the trait `fmt::Display` to be implemented

# Newtype Pattern

A newtype pattern is a [[2. Structs and structure related data|struct]] that holds a single field of another type (called a *wrapper*). This has multiple benefits:
- Type safety: if you have a struct that holds the type `i32`, you can't use *any* `i32` on methods and functions that require it, you need to use the struct
- Implementation of traits : it would [[Traits#Implementing trait on a type|normally not be possible to implement an external trait to an external type]], but with a wrapper, it is possible (since the external type becomes an internal one)