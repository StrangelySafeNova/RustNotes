Every [[References|reference]] has a lifetime, which is the time for which it is valid
Usually, lifetime *are inferred*, but we may want to explicitly define a specific desired lifetime behavior

### Preventing dandling references
Consider the following **it will not compile**
```rust
fn main() {
    let r;
	
    {
        let x = 5;
        r = &x;
    } // x dropped here
	
    println!("r: {r}");
} // r dropped here
```

Here, rust determines that `x` is dropped, but a `r`, which is a reference to `x`, is not dropped, as its scope is bigger
How does rust determine when to drop a value?

### The Borrow Checker
The borrow checker compares all the scopes to determine if all borrows are valid
```rust
fn main() {
    let r;                // ---------+-- 'a
                          //          |
    {                     //          |
        let x = 5;        // -+-- 'b  |
        r = &x;           //  |       |
    }                     // -+       |
                          //          |
    println!("r: {r}");   //          |
}                         // ---------+
```
Here, the lifetime of `r` is annotated with `'a`, and the lifetime of `x` is annotated as `'b`, since `'b` is shorter that `'a`, rust does not compile

Here is a visual representation with valid lifetimes
```rust
fn main() {
    let x = 5;            // ----------+-- 'b
                          //           |
    let r = &x;           // --+-- 'a  |
                          //   |       |
    println!("r: {r}");   //   |       |
                          // --+       |
}                         // ----------+
```

### Generic lifetimes in functions
Consider this:
```rust
fn main() {
    let string1 = String::from("abcd");
    let string2 = "xyz";
	
    let result = longest(string1.as_str(), string2);
    println!("The longest string is {result}");
}
```
```rust
fn longest(x: &str, y: &str) -> &str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```
This will not compile
```console
   Compiling chapter10 v0.1.0 (file:///projects/chapter10)
error[E0106]: missing lifetime specifier
 --> src/main.rs:9:33
  |
9 | fn longest(x: &str, y: &str) -> &str {
  |               ----     ----     ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but the signature does not say whether it is borrowed from `x` or `y`
help: consider introducing a named lifetime parameter
  |
9 | fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
  |           ++++     ++          ++          ++

For more information about this error, try `rustc --explain E0106`.
error: could not compile `chapter10` (bin "chapter10") due to 1 previous error
```

The problem here is that rust does not know which reference it will output (neither do we), therefore it could output references with *different lifetimes*. This is a problem, since rust cannot determine afterwards whether a reference used is still valid or not.

### Syntax
A explicitly precised lifetime annotation **does not** change how long a reference lives, rather it changes the relation between references
References must start with `'`, and are usually all lowercase and very short (usually the first lifetime is `'a`, the second `'b`, etc.)

```rust
&i32        // a reference
&'a i32     // a reference with an explicit lifetime
&'a mut i32 // a mutable reference with an explicit lifetime
```

### Syntax in functions
We declare them similarly to [[Generic Data Types|generic data types]], like so:
```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```
Note that this means that **the returned reference will be valid so long as all references with the same generic lifetime annotation are valid**

In other words, the returned reference will have the same lifetime as the inputted reference with the shortest lifetime
Notice that this does not create a new lifetime, the process is the following:
1. The lifetime `'a` is determined to be the smallest of all of the reference's lifetime
2. The compiler will not compile if the returned value does not have the `'a` lifetime
3. The returned reference has a lifetime of `'a`

This compiles
```rust
fn main() {
    let string1 = String::from("long string is long");

    {
        let string2 = String::from("xyz");
        let result = longest(string1.as_str(), string2.as_str());
        println!("The longest string is {result}");
    }
}
```

This does not compile
```rust
fn main() {
    let string1 = String::from("long string is long");
    let result;
    {
        let string2 = String::from("xyz");
        result = longest(string1.as_str(), string2.as_str());
    }
    println!("The longest string is {result}");
}
```


### Lifetime thinking
```rust
fn longest<'a>(x: &'a str, y: &str) -> &'a str {
    x
}
```
This compiles, even though we did not specify a lifetime for `y`, since `y` will never be returned

This will not compile, however:
```rust
fn longest<'a>(x: &str, y: &str) -> &'a str {
    let result = String::from("really long string");
    result.as_str()
}
```
Since `'a` does not refer to any existing lifetime, this will not compile


### Syntax in [[2. Structs and structure related data|structs]]
```rust
struct ImportantExcerpt<'a> {
    part: &'a str,
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().unwrap();
    let i = ImportantExcerpt {
        part: first_sentence,
    };
}
```
This means that an instance of `ImportantExcerpt` cannot outlive the reference it holds

### Lifetime elision
```rust
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();
	
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }
	
    &s[..]
}
```
This compiles, even if the lifetime was not specified

To infer lifetimes, rust does the following
For inputs:
	Every parameter gets its own generic lifetime (ex. `fn foo<'a>(x: &'a i32)`, `fn foo<'a, 'b>(x: &'a i32, y: &'b i32)`)
For outputs:
1. If there is only 1 parameters, the return value gets the lifetime of the parameters
2. If there are multiple parameters, but one of them is `&self` or `&mut self` (in a method), the output will get the lifetime of `self`

If, after this, the compiler still cannot determine the lifetime of the output, it will not compile

### Syntax with methods
To declare, we do it similarly to [[Generic Data Types|generic data types]]:
```rust
impl<'a> ImportantExcerpt<'a> {
    fn level(&self) -> i32 {
        3
    }
}
```
Note that we do need the `<'a>` in the first line(if the [[2. Structs and structure related data|struct]] has a lifetime specified), but we do not need to specify it in the method declaration, because rust will infer (see [[Lifetimes#Lifetime elision]])

This also works:
```rust
impl<'a> ImportantExcerpt<'a> {
    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("Attention please: {announcement}");
        self.part
    }
}
```


### Static lifetime
A special life time is the `'static` lifetime denotation:
```rust
let s: &'static str = "I have a static lifetime.";
```
This means that the reference will be available for the **entire program** (to use sparingly)

### Example
```rust
use std::fmt::Display;

fn longest_with_an_announcement<'a, T>(
    x: &'a str,
    y: &'a str,
    ann: T,
) -> &'a str
where
    T: Display,
{
    println!("Announcement! {ann}");
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```
