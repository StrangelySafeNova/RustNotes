Iterators make a sequence, an iteration (similar to a [[For|for loop]])
Iterators **do not do anything alone**
The following does nothing:
```rust
let v1 = vec![1, 2, 3];
let v1_iter = v1.iter();
```
The iterator, however, is stored, and can be used.

For example, like so:
```rust
    let v1 = vec![1, 2, 3];

    let v1_iter = v1.iter();

    for val in v1_iter {
        println!("Got: {val}");
    }
```
Rust normally automatically creates an iterator under the hood, but here we explicitly create it

## `Next`

NOTE: `.next()` **returns the value it iterates over (the value that cannot be accessed anymore after the iteration)**

The only trait an iterator must have is the `next` trait, this trait is called to go to the next iteration, and defined as so:
```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;

    // methods with default implementations elided
}
```
(The `type Item` will be discussed in [[Advanced traits#Placeholder types in traits definition|types]])

We can manually iterate over an element by calling the `next` method
```rust
    #[test]
    fn iterator_demonstration() {
        let v1 = vec![1, 2, 3];

        let mut v1_iter = v1.iter();

        assert_eq!(v1_iter.next(), Some(&1));
        assert_eq!(v1_iter.next(), Some(&2));
        assert_eq!(v1_iter.next(), Some(&3));
        assert_eq!(v1_iter.next(), None);
    }
```
Note: `next` requires a [[Mutability|mutable reference]]

The iteration will "eat up" the iterator
There are 3 types of return possible:
- `iter` return immutable references
- `iter_mut` returns mutable references
- `into_iter` takes ownership of the values, and returns the actual values

## Consuming the iterator

Methods that consume the iterator are called *consuming adaptors*, we cannot use the iterator afterwards:
```rust
    #[test]
    fn iterator_sum() {
        let v1 = vec![1, 2, 3];

        let v1_iter = v1.iter();

        let total: i32 = v1_iter.sum();

        assert_eq!(total, 6);
    }
```
It is impossible to use `v1_iter` after `sum` is called, since the iterator no longer exists

## Producing iterators from iterators
Methods that do not consume the original iterator are called *iterator adaptors*

An example is `map`, which runs over the iterator and modifies the value with a [[Closures|closure]]
```rust
    let v1: Vec<i32> = vec![1, 2, 3];

    let v2: Vec<_> = v1.iter().map(|x| x + 1).collect();

    assert_eq!(v2, vec![2, 3, 4]);
```
(The `_` in `Vec<_>` makes Mr. Compiler infer what type will go in the vector)


## Capturing environment

Many iterators use closures as arguments, and those are usually used to capture the environment
```rust
fn shoes_in_size(shoes: Vec<Shoe>, shoe_size: u32) -> Vec<Shoe> {
    shoes.into_iter().filter(|s| s.size == shoe_size).collect()
}
```