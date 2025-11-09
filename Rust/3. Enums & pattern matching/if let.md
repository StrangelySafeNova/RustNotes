Consider the following [[14. Patterns and Matching|match]] ([[Match with enums]]) instance:
```rust
    let config_max = Some(3u8);
    match config_max {
        Some(max) => println!("The maximum is configured to be {max}"),
        _ => (),
    }
```
To specify a single match case, then have to put a wildcard for all other possibilities can cluster a code

It is much clearer to use a [[If Expressions|if]] [[Variables|let]]:
```rust
    let config_max = Some(3u8);
    if let Some(max) = config_max {
        println!("The maximum is configured to be {max}");
    }
```

We can also do something on all other case with `else`
```rust
    let mut count = 0;
    if let Coin::Quarter(state) = coin {
        println!("State quarter from {state:?}!");
    } else {
        count += 1;
    }
```

The above is equivalent to the below
```rust
    let mut count = 0;
    match coin {
        Coin::Quarter(state) => println!("State quarter from {state:?}!"),
        _ => count += 1,
    }
```