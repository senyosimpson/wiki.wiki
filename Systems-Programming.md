## Common bugs

### Double Free

This is when memory is freed twice. This causes undefined behaviour.

1. A pointer is created that points at some piece of memory
2. The memory is freed and returned to the heap
3. At this point, the pointer still points to that same memory location
4. The memory can/is reallocated
5. When free is called again on the first pointer, we don't know what is using it. This can cause any number of undefined behaviours in the program and is exploitable

### Rough Note - Non blocking sockets

Using `ioctl` - [source](https://github.com/rust-lang/rust/blob/cb3c4ee7187b045683cb9b86135dbbb766471091/library/std/src/sys/unix/net.rs#L393)
```
libc::ioctl(*self.as_inner(), libc::FIONBIO, &mut nonblocking)
```

Using SOCK_NONBLOCK - [source](https://github.com/tokio-rs/mio/blob/441367ba70b78989f4de577917f6e8ddfd744063/src/sys/unix/net.rs#L25)
```
let socket_type = socket_type | libc::SOCK_NONBLOCK | libc::SOCK_CLOEXEC;
```

Using a file descriptor - [source](https://github.com/smol-rs/async-io/blob/1634117d206e6fa73647be90c1a42676f24115d3/src/lib.rs#L531-L539)

```
let mut res = libc::fcntl(fd, libc::F_GETFL);
if res != -1 {
    res = libc::fcntl(fd, libc::F_SETFL, res | libc::O_NONBLOCK);
```