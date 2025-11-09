You can use [[Trait objects for different types|dynamic traits]] to create states in a [[2. Structs and structure related data|struct]]

```rust
pub struct Post {
    state: Option<Box<dyn State>>,
    content: String,
}

impl Post {
    pub fn new() -> Post {
        Post {
            state: Some(Box::new(Draft {})),
            content: String::new(),
        }
    }
	
    pub fn add_text(&mut self, text: &str) {
        self.content.push_str(text);
    }
	
    pub fn request_review(&mut self) {
        if let Some(s) = self.state.take() {
            self.state = Some(s.request_review())
        }
    }
}

trait State {
    fn request_review(self: Box<Self>) -> Box<dyn State>;
}

struct Draft {}

impl State for Draft {
    fn request_review(self: Box<Self>) -> Box<dyn State> {
        Box::new(PendingReview {})
    }
}

struct PendingReview {}

impl State for PendingReview {
    fn request_review(self: Box<Self>) -> Box<dyn State> {
        self
    }
}
```
Here, the struct `Post` always starts as a `Draft`, then becomes `PendingReview` and finally `Published`. This is possible because we use `dyn State`

The `.take()` in `self.state.take()` is an [[Option enum]] method that take a `Some()` value's ownership and leaves `None` where it was before



# Fuck oop, next chapter
