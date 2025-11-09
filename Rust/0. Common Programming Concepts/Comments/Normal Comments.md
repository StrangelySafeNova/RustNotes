Normal comments are like so:
```rust
// I am a comment
```

Comments can be put at the end of a line
```rust
let a = b; // I am also a comment
```

Usually, however, comments are put above the line they specify
```rust
// I am another comment
let a = b;
```

There is no multi-line comment, so you must specify that each line is a comment (though when a line is a comment, the comment spans until the end of that line)
```rust
// I am a
// multiple lines
// long
// comment
```