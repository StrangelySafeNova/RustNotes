Loops through a code until it is told to stop with `break` (equivalent to a `while true`)
`continue` will skip to the next iteration of the loop

Press `<C-c>` to stop the program

### Returning values
```rust
fn main() {
    let mut counter = 0;
	
    let result = loop {
        counter += 1;
		
        if counter == 10 {
            break counter * 2;
        }
    };
	
    println!("The result is {result}");
}
```
The return expression is this, as there is no `;`, making the `if` an expression
```rust
if counter == 10 {
	break counter * 2;
}
```


### Loop label

When `loop` are nested, a label might be a good idea
Consider the following: 
```rust
let mut count = 0;
'counting_up: loop {
    println!("count = {count}");
    let mut remaining = 10;

    loop {
        println!("remaining = {remaining}");
        if remaining == 9 {
            break;
        }
        if count == 2 {
            break 'counting_up;
        }
        remaining -= 1;
    }

    count += 1;
}
println!("End count = {count}");
```
```bash
# Output
count = 0
remaining = 10
remaining = 9
count = 1
remaining = 10
remaining = 9
count = 2
remaining = 10
End count = 2
```
The outermost loop has the `'counting_up` label, the inner one has none

Labels have the format : `'labelName: loop {}` where `labelName` is the label given to the loop