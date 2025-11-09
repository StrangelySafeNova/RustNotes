```rust
{                      // s is not valid here, it’s not yet declared
	let s = "hello";   // s is valid from this point forward
		
    // do stuff with s
}                      // this scope is now over, and s is no longer valid
```

The variable `s` can be used as long as it is in scope