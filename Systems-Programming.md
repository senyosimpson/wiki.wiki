## Common bugs

### Double Free

This is when memory is freed twice. This causes undefined behaviour.

1. A pointer is created that points at some piece of memory
2. The memory is freed and returned to the heap
3. At this point, the pointer still points to that same memory location
4. The memory can/is reallocated
5. When free is called again on the first pointer, we don't know what is using it. This can cause any number of undefined behaviours in the program and is exploitable

### Rough Note - Non blocking sockets

Using `ioctl`
```
libc::ioctl(*self.as_inner(), libc::FIONBIO, &mut nonblocking)
```

Using SOCK_NONBLOCK
```
let socket_type = socket_type | libc::SOCK_NONBLOCK | libc::SOCK_CLOEXEC;
```

Using a file descriptor

```
let mut res = libc::fcntl(fd, libc::F_GETFL);
if res != -1 {
    res = libc::fcntl(fd, libc::F_SETFL, res | libc::O_NONBLOCK);
```