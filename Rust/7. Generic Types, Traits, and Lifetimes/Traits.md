A trait is a functionality a type has, and a functionality that it can share
This can reduce repetition in the code

### Defining a trait
Like so:
```rust
pub trait Summary {
    fn summarize(&self) -> String;
}
```
Notice that we do not have the trait's methods bodies in the trait's declaration, only the method signature. (We will define them when we give the traits to specific types)
`pub` if the trait needs to be [[Modules control scope and privacy#Exposing path|public]]

### Implementing trait on a type
With the trait we defined above:format
```rust
pub struct NewsArticle {
    pub headline: String,
    pub location: String,
    pub author: String,
    pub content: String,
}

impl Summary for NewsArticle {
    fn summarize(&self) -> String {
        format!("{}, by {} ({})", self.headline, self.author, self.location)
    }
}

pub struct Tweet {
    pub username: String,
    pub content: String,
    pub reply: bool,
    pub retweet: bool,
}

impl Summary for Tweet {
    fn summarize(&self) -> String {
        format!("{}: {}", self.username, self.content)
    }
}
```
We implement with `impl` the trait for each type we want to have it, by following it with `for`
Notice that we define the function's body during the implementation

In another file, importing the previous file (`aggregator`)
```rust
use aggregator::{Summary, Tweet};

fn main() {
    let tweet = Tweet {
        username: String::from("horse_ebooks"),
        content: String::from(
            "of course, as you probably already know, people",
        ),
        reply: false,
        retweet: false,
    };

    println!("1 new tweet: {}", tweet.summarize());
}
```
```Output
1 new tweet: horse_ebooks: of course, as you probably already know, people
```

**Note that we can only implement a trait on a type if one of them is created locally. For example, we can implement `Summary` on `Vec<T>` (an external type), and we can implement `Display` (an external trait) on `Tweet`, however we cannot implement `Display` (an external trait) on `Vec<T>` (an external type)**


### Default implementation
To define the behavior of a method if it is not defined when implementing it , we simply define it when we create the trait, like so:
```rust
pub trait Summary {
    fn summarize(&self) -> String {
        String::from("(Read more...)")
    }
}
```
Then, we implement it to a type without defining it:
```rust
impl Summary for NewsArticle {}
```

Then, in `main`:
```rust
    let article = NewsArticle {
        headline: String::from("Penguins win the Stanley Cup Championship!"),
        location: String::from("Pittsburgh, PA, USA"),
        author: String::from("Iceburgh"),
        content: String::from(
            "The Pittsburgh Penguins once again are the best \
             hockey team in the NHL.",
        ),
    };
	
    println!("New article available! {}", article.summarize());
```
```Output
New article available! (Read more...)
```

Default implementations can call other implementations, even if they are not themselves default implementations:
```rust
pub trait Summary {
    fn summarize_author(&self) -> String;
	
    fn summarize(&self) -> String {
        format!("(Read more from {}...)", self.summarize_author())
    }
}
```
Though note that, to use this trait, we now need to implement `summarize_author` (but not `summarize`)
```rust
impl Summary for Tweet {
    fn summarize_author(&self) -> String {
        format!("@{}", self.username)
    }
}
```
In `main`:
```rust
    let tweet = Tweet {
        username: String::from("horse_ebooks"),
        content: String::from(
            "of course, as you probably already know, people",
        ),
        reply: false,
        retweet: false,
    };
	
    println!("1 new tweet: {}", tweet.summarize());
```
```Output
1 new tweet: (Read more from @horse_ebooks...)
```

Note that if you overwrite the default implementation, it is not possible to call the default implementation

### As parameters
```rust
pub fn notify(item: &impl Summary) {
    println!("Breaking news! {}", item.summarize());
}
```
By passing `impl Summary` as a parameter, we accept any type that has the `Summary` trait

#### Trait-bound syntax
The above is equivalent to using a [[Generic Data Types|generic type]]:
```rust
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
```


The difference is the following:
```rust
pub fn notify(item1: &impl Summary, item2: &impl Summary) {
```
```rust
pub fn notify<T: Summary>(item1: &T, item2: &T) {
```
In the latter case, both parameters must have the trait `Summary` **and must also be of the same type**

Notice the difference:
```rust
pub fn notify<T: Summary>(item1: &T, item2: &T) {
```
```rust
pub fn notify<T: Summary, U: Summary>(item1: &T, item2: &U) {
```


#### Specifying multiple traits
We can do so with the `+` operator:
```rust
pub fn notify(item: &(impl Summary + Display)) {
```
```rust
pub fn notify<T: Summary + Display>(item: &T) {
```

#### Where clauses for clearer traits
When there are many clauses, the code can get confusing:
```rust
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {
```

Using `where` can make it clearer:
```rust
fn some_function<T, U>(t: &T, u: &U) -> i32
where
    T: Display + Clone,
    U: Clone + Debug,
{
```


### Returning a value with a specific trait
Like so:
```rust
fn returns_summarizable() -> impl Summary {
    Tweet {
        username: String::from("horse_ebooks"),
        content: String::from(
            "of course, as you probably already know, people",
        ),
        reply: false,
        retweet: false,
    }
}
```
The `impl Summary` makes it so the return value must be of a type that has the `Summary` trait

However, the type returned must be the same on all paths (ex. the above function **cannot** return sometimes a `Tweet` and sometimes a `NewsArticle`) -- to have this, refer to [[13. OOP#Trait objects that allow multiple return types]]


### Conditional `impl` blocks
```rust
use std::fmt::Display;

struct Pair<T> {
    x: T,
    y: T,
}

impl<T> Pair<T> {
    fn new(x: T, y: T) -> Self {
        Self { x, y }
    }
}

impl<T: Display + PartialOrd> Pair<T> {
    fn cmp_display(&self) {
        if self.x >= self.y {
            println!("The largest member is x = {}", self.x);
        } else {
            println!("The largest member is y = {}", self.y);
        }
    }
}
```
Here, the `cmp_display` is only implemented if `Pair<T>` has the `Display` and the `PartialOrd` traits, but it will always have the `new` implemented

Using this we can implement a trait on any type that has another specific trait
For example, in the standard library:
```rust
impl<T: Display> ToString for T {
    // --snip--
}
```
Here, we implement the `ToString` trait for any type that has the `Display` trait, by using a [[Generic Data Types|generic data types]]
