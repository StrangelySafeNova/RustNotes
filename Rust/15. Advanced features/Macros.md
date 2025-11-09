Macros are bits of code that generate more code

Writing macros is very complex, [here](file:///home/nova/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/share/doc/rust/html/book/ch20-05-macros.html) is the rust book's page on it, and [here](https://veykril.github.io/tlborm/) is a separate book just for macros

# Declarative macros

Declared with `macro_rules!`, uses a general match expression. They are the most basic types of macros.

# Procedural macros

These are the `#[something]`, they function more like functions. They can be used to, for example, implement a trait very simply.
They take and return `TokenStream`s
The must take the form `#[derive(MyMacro)]` and go above an [[3. Enums & pattern matching|enum]] or a [[2. Structs and structure related data|struct]]

# Attribute-like macros

These are like procedural macros, except they take the form `#[MyMacro]` (without `[derive]`) and allow for more complex operations, they can also be put before functions and such.

# Function-like macros

These are similar to declarative macros, but they use a `TokenStream`
