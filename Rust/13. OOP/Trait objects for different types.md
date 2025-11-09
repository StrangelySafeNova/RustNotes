We used [[Vec<T>#Vectors with enums|vectors and enums]] to store values of different types in a single vector

Sometimes, this is not the desired behavior

Example (note, `dyn` is treated in [[Advanced traits#Placeholder types in traits definition|types]]):
```rust
pub trait Draw {
    fn draw(&self);
}

pub struct Screen {
    pub components: Vec<Box<dyn Draw>>,
}

impl Screen {
    pub fn run(&self) {
        for component in self.components.iter() {
            component.draw();
        }
    }
}
```

With this, we can have multiple values in `components` with different types, as long as they have the `Draw` [[Traits|trait]]


Note that, unlike with [[Generic Data Types]], using this method *costs runtime performance*