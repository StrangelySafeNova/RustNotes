([[Traits]])

In rust, [[12. Concurrency|concurrency]] features are few and far between. Most of the features in this chapter are not part of the language, but the standard library

2 concurrency features are embedded in the language: the `std::marker` traits `Send` and `Sync`

## Transfer [[1. Ownership|ownership]] with `Send`

`Send` makes it so the type can be transferred from a [[Threads|thread]] to another. Almost all types have this behavior, one of the exception is [[Rc<T>]], since the reference count could be changed by 2 threads at the same time

Any type composed entirely of `Send` types is automatically marked as `Send` as well
Almost all [[-1. Data Types|primitive types]] have send, one exception is [[Unsafe rust#Raw pointers|raw pointers]]


## Access from multiple threads with `Sync`

The trait `Sync` makes it so the data can be referenced to by multiple threads

Like `Send`, most primitive types have this trait, exception again are types like `Rc<T>`

## Implementing `Send` and `Sync` manually is not safe

Since types that implement `Send` and `Sync` are also automatically `Send` and `Sync`, we don't have to manually give them to our type

If you want to give them yourself, it is [[Unsafe rust]]
 , we don't have to manually give them to our type

If you want to give them yourself, it is [[Unsafe rust]]