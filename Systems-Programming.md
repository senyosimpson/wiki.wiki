## Common bugs

### Double Free

This is when memory is freed twice. This causes undefined behaviour.

1. A pointer is created that points at some piece of memory
2. The memory is freed and returned to the heap
3. At this point, the pointer still points to that same memory location
4. The memory can/is reallocated
5. When free is called again on the first pointer, we don't know what is using it. This can cause any number of undefined behaviours in the program and is exploitable