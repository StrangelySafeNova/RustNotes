Unsafe rust allows you to bypass certain safety features at compile time, and just have them at runtime

# Unsafe superpowers
When using unsafe rust, 5 superpowers are now available:
1. [[Dereferencing]] a raw pointer
2. Call an unsafe function or method
3. Access or modify a mutable static variable
4. Implement an unsafe trait
5. Access fields of a `union`

Note: **no other safety feature is bypassed**

## Dereferencing a raw pointer

### Raw pointers
Raw pointers are like a [[References|reference]] or a [[11. Smart Pointers|smart pointer]], however they are allowed things those other types are not:
- They are allowed to ignore the borrowing rules by having both immutable and mutable pointers or multiple mutable pointers to the same location
- They aren’t guaranteed to point to valid memory
- They are allowed to be null
- They don’t implement any automatic cleanup

Raw pointers can be mutable (written `*mut T`) or immutable (written `*const T`), being *immutable* means that it cannot be assigned right after being dereferenced.

Note: the `*` in the name isn't the actual reference, it's just the name
### Dereferencing the guy
It is possible to declare a raw pointer in safe space, but dereferencing it can be dangerous and must be done in `unsafe` space

```rust
    let mut num = 5;

    let r1 = &raw const num;
    let r2 = &raw mut num;

    unsafe {
        println!("r1 is: {}", *r1);
        println!("r2 is: {}", *r2);
    }
```

## Unsafe functions or methods

```rust
    unsafe fn dangerous() {}

    unsafe {
        dangerous();
    }
```

### Creating a safe abstraction over unsafe code
It is not recommended to have an entire function be unsafe

Instead, have a safe function that makes sure the unsafe code can never get an error

### Using `extern` to call external code
This is rust's FFI (foreign function interface) -- it allows rust to call functions from other languages ([to export to other languages](file:///home/nova/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/share/doc/rust/html/book/ch20-01-unsafe-rust.html#calling-rust-functions-from-other-languages))

This is inherently unsafe, as other languages do not enforce rust's safety rules

```rust
unsafe extern "C" {
    fn abs(input: i32) -> i32;
}

fn main() {
    unsafe {
        println!("Absolute value of -3 according to C: {}", abs(-3));
    }
}
```

## Accessing or modifying a mutable static variable
With unsafe rust, you can modify a global variable (static)
### Global variables

Global variables are declared like so:
```rust
static HELLO_WORLD: &str = "Hello, world!";
// -- -- //
static GLOBAL_VARIABLE_NAME: type = VALUE;
```

## Implementing unsafe traits
A trait is unsafe if one or more of its method is unsafe 
(from book: `A trait is unsafe when at least one of its methods has some invariant that the compiler can’t verify`)

```rust
unsafe trait Foo {
    // methods go here
}

unsafe impl Foo for i32 {
    // method implementations go here
}
```

## Accessing fields of a union
[For C FFI stuff](file:///home/nova/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/share/doc/rust/html/book/ch20-01-unsafe-rust.html#accessing-fields-of-a-union)

# Using [Miri](https://github.com/rust-lang/miri)
Miri is an official rust tool to check for undefined behavior

# Using unsafe code
Using unsafe code is perfectly normal and fine