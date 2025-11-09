### Rules of referencing
- At any given time, you can have _either_ one mutable reference _or_ any number of immutable references.
- References must always point to existing (valid) values

### What is referencing
A reference lets us use a value without actually moving it, therefore eliminating the possibility of it being destroyed when going out of scope

```rust
fn main() {
    let s1 = String::from("hello");

    let len = calculate_length(&s1);

    println!("The length of '{s1}' is {len}.");
}

fn calculate_length(s: &String) -> usize {
    s.len()
}
```
Here, the reference of `s1` is `&s1`. Notice that the value of `s` (the parameter where `s1` is put in) is `&String` instead of `String`

The following illustrates what is happening
![[Pasted image 20241109210310.png]]
A reference is therefore essentially a pointer, except its value is guaranteed

To create a reference simply have the name of the variable preceded by `&`.
This is called **borrowing**

### [[Mutability]]

By default, a reference is **immutable**, the following code results in a compile error:
```rust
fn main() {
    let s = String::from("hello");

    change(&s);
}

fn change(some_string: &String) {
    some_string.push_str(", world");
}
```
As `&s` cannot be changed

To fix this, we create a *mutable reference*
First, we need the variable to be mutable, then we create the mutable reference by prefixing `&mut ` (as opposed to simply `&`)
```rust
fn main() {
    let mut s = String::from("hello");

    change(&mut s);
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");
}
```


Mutable references have one big "downside", however. It is that **if there is a mutable reference to a variable, no other references can be made at a time, even immutable ones**
Both of the following result in compile errors
```rust
let mut s = String::from("hello");

let r1 = &mut s;
let r2 = &mut s;

println!("{}, {}", r1, r2);
```
```rust
let mut s = String::from("hello");

let r1 = &s; // no problem
let r2 = &s; // no problem
let r3 = &mut s; // BIG PROBLEM

println!("{}, {}, and {}", r1, r2, r3);
```

The following is perfectly valid:
```rust
let mut s = String::from("hello");

{
    let r1 = &mut s;
} // r1 goes out of scope here, so we can make a new reference with no problems.

let r2 = &mut s;
```


If references are no longer used, they are considered non-existent, therefore the following compiles:
```rust
let mut s = String::from("hello");

let r1 = &s; // no problem
let r2 = &s; // no problem
println!("{r1} and {r2}");
// variables r1 and r2 will not be used after this point

let r3 = &mut s; // no problem
println!("{r3}");
```
A reference’s scope starts from where it is introduced and continues through the last time that reference is used.


### Dangling references
```rust
fn main() {
    let reference_to_nothing = dangle();
}

fn dangle() -> &String {
    let s = String::from("hello");

    &s
}
```
This is an error, since the reference returned refers to a value that no longer exists (`s` is dropped when the function `dangle` ends)
If this was allowed, `reference_to_nothing` would point to a value we have no idea contains, since it would have been returned to the memory allocator and possibly allocated another value


Another type of reference is [[Slice type|slices]]