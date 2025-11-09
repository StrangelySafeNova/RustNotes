# Matching literals
You can match literals directly

```rust
    let x = 1;
	
    match x {
        1 => println!("one"),
        2 => println!("two"),
        3 => println!("three"),
        _ => println!("anything"),
    }
```


# Matching named variables
Be careful when matching, as it creates a new [[Variable scope|scope]]

```rust
    let x = Some(5);
    let y = 10;

    match x {
        Some(50) => println!("Got 50"),
        Some(y) => println!("Matched, y = {y}"),
        _ => println!("Default case, x = {x:?}"),
    }
```
As the `y` in the match expression is a *new variable*,  the code outputs: `Matched, y = 5`
(the y serves as a wildcard to match anything that is in `Some`)

# Matching multiple patterns
The `|` (`OR` operator) can be used to match multiple patterns

```rust
    let x = 1;

    match x {
        1 | 2 => println!("one or two"),
        3 => println!("three"),
        _ => println!("anything"),
    }
```

# Matching a range with `..=`
Can match any value in a range (inclusively)
This is only possible with numeric or `char` values

```rust
    let x = 5;

    match x {
        1..=5 => println!("one through five"),
        _ => println!("something else"),
    }
```

# Destructuring to break values appart
It is possible to destructure structured values (such as [[2. Structs and structure related data|structs]], [[3. Enums & pattern matching|enums]], and [[Tuple|tuples]])

## Destructuring structs
```rust
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p = Point { x: 0, y: 7 };
	
	match p {	
        Point { x, y: 0 } => println!("On the x axis at {x}"),
        Point { x: 0, y } => println!("On the y axis at {y}"),
        Point { x, y } => println!("On neither axis: ({x}, {y})");
    }
}
```
Here, we match `x` and `y` of our struct, individually

## Destructuring enums
Note: we already did this with [[Option enum#Match with enums Matching|matching the Option enum]]

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

fn main() {
    let msg = Message::ChangeColor(0, 160, 255);

    match msg {
        Message::Quit => {
            println!("The Quit variant has no data to destructure.");
        }
        Message::Move { x, y } => {
            println!("Move in the x direction {x} and in the y direction {y}");
        }
        Message::Write(text) => {
            println!("Text message: {text}");
        }
        Message::ChangeColor(r, g, b) => {
            println!("Change the color to red {r}, green {g}, and blue {b}");
        }
    }
}
```

## Destructuring nested structs and enums
Just match

```rust
enum Color {
    Rgb(i32, i32, i32),
    Hsv(i32, i32, i32),
}

enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(Color),
}

fn main() {
    let msg = Message::ChangeColor(Color::Hsv(0, 160, 255));

    match msg {
        Message::ChangeColor(Color::Rgb(r, g, b)) => {
            println!("Change color to red {r}, green {g}, and blue {b}");
        }
        Message::ChangeColor(Color::Hsv(h, s, v)) => {
            println!("Change color to hue {h}, saturation {s}, value {v}");
        }
        _ => (),
    }
}
```

## Destructuring Structs and tuples

Destructuring can become very complex with tuples
```rust
let ((feet, inches), Point { x, y }) = ((3, 10), Point { x: 3, y: -10 });
```

# Ignoring values in a pattern

## Ignoring an entire value with `_`

This matches everything, but will ignore it (we won't be able to use the value)
This can be used for every match

```rust
fn foo(_: i32, y: i32) {
    println!("This code only uses the y parameter: {y}");
}

fn main() {
    foo(3, 4);
}
```
## Ignoring part a value with a nested `_`

```rust
    let numbers = (2, 4, 8, 16, 32);
	
    match numbers {
        (first, _, third, _, fifth) => {
            println!("Some numbers: {first}, {third}, {fifth}")
        }
    }
```

## Ignoring a variable by starting its name with `_`
When a variable is not used, to not get any error, we can start its name by `_`

Note that this **is different than only using `_`**: when only using `_`, the variable never gets a value (in fact, no variable is ever created)

## Ignoring the remaining part of a value with `..`
Note that it adapts to accommodate as many values as necessary
```rust
    struct Point {
        x: i32,
        y: i32,
        z: i32,
    }

    let origin = Point { x: 0, y: 0, z: 0 };

    match origin {
        Point { x, .. } => println!("x is {x}"),
    }
```
This will ignore every value after `x`


```rust
fn main() {
    let numbers = (2, 4, 8, 16, 32);

    match numbers {
        (first, .., last) => {
            println!("Some numbers: {first}, {last}");
        }
    }
}
```
This will ignore every value between the first and the last values

(note that this must be precise, rust cannot guess which value it should take)

# Match guards
*Only in match statements*

A match guard is an additional [[If Expressions|conditional]] (`if`) added to a match arm.
This allows for more complex matching, as for the expression to be executed, the pattern must match the value, and return `true` to the match guard

```rust
    let num = Some(4);

    match num {
        Some(x) if x % 2 == 0 => println!("The number {x} is even"),
        Some(x) => println!("The number {x} is odd"),
        None => (),
    }
```

Match guards allow us to check if a matched value is equal to a variable outside the local scope (without shadowing it)
```rust
fn main() {
    let x = Some(5);
    let y = 10;

    match x {
        Some(50) => println!("Got 50"),
        Some(n) if n == y => println!("Matched, n = {n}"),
        _ => println!("Default case, x = {x:?}"),
    }

    println!("at the end: x = {x:?}, y = {y}");
}
```

If multiple values can be matched (with `|`) the match guard applies to *all* of them

# Using `@` to match, and declare
The `@` operator lets us create a variable at the same time as we are testing for a pattern

```rust
    enum Message {
        Hello { id: i32 },
    }

    let msg = Message::Hello { id: 5 };

    match msg {
        Message::Hello {
            id: id_variable @ 3..=7,
        } => println!("Found an id in range: {id_variable}"),
        Message::Hello { id: 10..=12 } => {
            println!("Found an id in another range")
        }
        Message::Hello { id } => println!("Found some other id: {id}"),
    }
```

Note : this is useful when the match does not originally have a name:
```rust
    let msg_2 = 5;
	
    match msg_2 {
        id @ 3..=7 => println!("Found an id in range: {id}"),
        _ => println!("Found other id")
    }
```