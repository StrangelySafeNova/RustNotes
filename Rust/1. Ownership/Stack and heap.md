## Stack

Stores value in order with a principle of LIFO (last in, first out)

Adding data to the stack is called *pushing into* the stack
Removing data from the stack is called *popping off* the stack

## Heap

The heap is less organised than the stack, when adding data to the heap, the memory allocator finds an empty spot big enough, marks it used, and returns a *[[11. Smart Pointers|pointer]]* (which is the address of the location) this is *allocating on the heap* or just *allocating* 
Since the pointer is of fixed value, it is possible to push it onto the stack, but for the actual data, you must follow the pointer


## Speed
Pushing to the stack is always faster than allocating to the heap
Accessing data from the stack is always faster than accessing data from the heap

## Functions
When a function is called, the values passed onto the function and the function's local variables get pushed into the stack
When the function ends, these are popped off the stack