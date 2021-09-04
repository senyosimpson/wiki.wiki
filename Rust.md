# Rust

A collection of notes on Rust

***

## Casting pointers

Since pointers are the same size, it is **always** valid to cast a pointer from any `x` to any `y`

```
*mut x as *mut y
```

However, it is not always valid to *dereference* them. This often has to do with byte sizes. For example, a char is represented by 1 byte while an integer is represented by 8 bytes. Assume we have an array `x`. For a char pointer, `x[4]` will refer to the 4th byte from the base address whereas `x[4]` for an integer will refer to the 32nd byte as it counts in 8 byte steps.

## Implementing traits

It is "possible" to implement a trait on another trait. In reality, we can implement a trait on all types that implement another trait. This is done through trait bounds.

```rust
trait MyTrait {
    fn do_something(&self);
```
Using trait bounds, we can implement `MyTrait` on all types that implement another trait through trait bounds.

```rust
impl<T: OtherTrait> MyTrait for T {
    fn do_something(&self) {
        // logic goes here
    }
}
```

## `'static` as a trait bound

As a trait bound, `'static` means the type does not contain any non-static references. This means that a function can hold the type for as long as it needs and it will not become invalid unless *it* drops it. Owned data always contains a `'static` lifetime bound - the function taking ownership guarantees the type will be valid as long as it is valid. References to owned data usually do not contain a `'static` life bound however.

```rust
fn print(input: impl Debug + 'static) {
    println!("'static value passed in is: {:?}", input);
}

fn run() {
    // i is owned and contains no references, thus it's 'static.
    // we know the function `print` can hold onto the type as long
    // it needs to since it owns it.
    let i = 5;
    print(i);

    // &i only has the lifetime defined by the scope of
    // run(), so it's not 'static. Once `run` goes out of
    // scope, the function type becomes invalid.
    print(&i);
}
``` 


## Trait visibility

The functions in a trait inherit the visibility of the trait

## Clone vs Copy

* [`Copy` docs](https://doc.rust-lang.org/std/marker/trait.Copy.html)  
* [`Clone` docs](https://doc.rust-lang.org/std/clone/trait.Clone.html)


`Copy` is implemented by types that can be duplicated by copying bits. They are *implicit*.

```rust
// From the docs

#[derive(Debug, Copy, Clone)]
struct Foo;

let x = Foo;

let y = x;

// `y` is a copy of `x`

// We can still access x here since the value was not moved
println!("{:?}", x);
```

A type can be implement `Copy` if all its component types implement `Copy`. Any type that implements `Copy` must also implement `Clone` as `Clone` is a supertrait of `Copy`.

> A type that *can* implement `Copy` should. However, it becomes part of your API and therefore should be done after careful consideration

`Clone` is necessary when some data needs to be copied *safely*. An example is `String` - in this case, if there is a copy, the pointer to the underlying buffer is copied meaning there are two owners of the data. This is a source of bugs. Instead, we need to copy the underlying data. This is where `Clone` is useful.

Using `Clone` is explicit - we have to call it.

```rust
let x_clone = x.clone()
```

## Supertraits

## Git dependencies using Cargo

[Linkerd proxy]: https://github.com/linkerd/linkerd2-proxy

Dependencies can be fetched directly from Git

```toml
[dependencies]
rand = { git = "https://github.com/rust-lang-nursery/rand" }
```
This will use the default branch. You can also specify the keys `branch`, `tag`, `rev` to be more specific.

```toml
[dependencies]
rand = { git = "https://github.com/rust-lang-nursery/rand" branch = "next" }
```

You can also fetch sub-crates. This is done by naming the dependency by the name of the sub-crate. Let's look at the [Linkerd proxy]. The sub-crate we are interested in is [`linkerd-signal`](https://github.com/linkerd/linkerd2-proxy/tree/main/linkerd/signal). If we look at its `Cargo.toml`, we see the name is `linkerd-signal`. To use that sub-crate

```toml
[dependencies]
linkerd-signal = { git = "https://github.com/linkerd/linkerd2-proxy.git" }
```

Notice how the Git path still points to the top-level repository. Cargo will sort out the rest for you.

## Setting vector lengths


I do not understand this well yet - my mental model is not well developed. You can force the length of a vector to change by using [`set_len`](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.set_len). This is useful in cases where the vector is a buffer for some other code, common in FFI. Why this is necessary I'm not yet sure but without it, the vector's length is not updated.

## Implementing traits on generic parameters

Often times, we want to implement a trait over a set of behaviour. Something like

```rust
impl<T> MyTrait for T where T: Send + Sync
```
An interesting caveat here is that you can "basically" only do it once. If you try and implement your trait over another set of behaviour

```rust
impl<T> MyTrait for T where T: Clone + Copy
```
you're likely to get a conflicting implementations error. Why? Because you cannot guarantee a type `T` has not implemented all of the traits specified. If it has, it will then have conflicting implementations i.e should it use the implementation for `Send + Sync` or `Clone + Copy`. The simplest solution is to do

```rust
impl<T> MyTrait for T where T: Send + Sync + Clone + Copy
```
however this might not actually serve your design needs. It also enforces a contract you may not want to enforce (i.e that it implements all those 4 traits). Often times, the way around that is to implement the trait for that specific type. Outside of that, I am not yet sure what the solution is - possibly just better design.

## Async traits

Currently it is not possible to set async functions within a trait. The below code snippet is not valid

```rust
trait MyTrait {
    pub async fn my_fn() -> u8 {}
}
```

Fortunately, we can get around this. In a function signature `async`, amongst other things, automatically converts your function to have a Future as an output.

```rust
async fn my_fn() -> u8 {}
```
is the same as

```rust
fn my_fn() -> Future<Output = u8>
```

We can utilise this within a trait to create traits with async functions

```rust
trait MyTrait {
    type Output: Future<Output = io::Result<()>>; // This bounds the type
    fn my_fn() -> Future<Self::Output>
}
```

## Sync and Send

Grabbed this from the [Rustonomicon](https://doc.rust-lang.org/nomicon/send-and-sync.html)

* A type is `Send` if it is safe to send it to another thread.
* A type is `Sync` if it is safe to share between threads (T is `Sync` if and only if &T is `Send`)

Both these traits are

* autotraits - They are automatically implemented if a type is composed entirely of types that are `Send` and `Sync` 
* marker traits - They have no associated functions. Their purpose is to inform that the types are guaranteed to uphold the above two conditions
* unsafe - They are unsafe to implement

You can implement them for your type as follows

```rust

struct Foo;

unsafe impl Send for Foo {}
unsafe impl Sync for Foo {}
```

## Pinning

https://rust-lang.github.io/async-book/04_pinning/01_chapter.html

## State Machines

Rust is able to represent state machines quite elegantly. Due to its type system, you can make sure invariants are upheld through the design. For a walkthrough of this, checkout [this blog post](https://hoverbear.org/blog/rust-state-machine-pattern/). Examples take inspiration from it.

To use a real life example, we can do some basic modeling of [Raft](https://raft.github.io/) (no knowledge needed). A node in a Raft cluster can be in one of 3 states:

* Candidate
* Follower
* Leader

The possible transitions are:

* Follower -> Candidate
* Candidate -> Leader
* Candidate -> Follower
* Leader -> Follower

Therefore the only invalid state transition is: Follower -> Leader.

Now we can start modeling this. We have a struct `Node` that represents a node in the cluster

```rust
struct Node<S> {
  ...
  state: S
}
```
`S` is a generic parameter over the possible states. Our states are also structs

```rust
struct Follower; // In reality, these are likely to hold some data
struct Candidate;
struct Leader;
```

In Raft, all nodes start in the `Follower` state. We can define a function `new` for that state *only*.

```rust
impl Node<Follower> {
  pub fn new() -> Node<Follower> {
    ..
    state: Follower {}
  }
}
```

We can initialise this like so

```rust
let follower = Node::<Follower>::new();
```

The important thing is that we can't do this for other states! If we do

```rust
let leader = Node::<Leader>::new();
```

we will get an error because we haven't defined the function `new` for `Node<Leader>`. This is super sweet! The next thing we need to be able to do is have state transitions enforceable by the compiler. We can do this using the `From` trait. If we want to transition from `Follower` to `Candidate` we can implement `From` for it.

```rust
impl From<Node<Follower>> for Node<Candidate> {
  fn from(state: Node<Follower>) -> Node<Candidate> {
    let candidate = Node {
      ..
      state: Candidate
    }
    candidate
  }
}
```

We can use it as such

```rust
let follower = Node { state: Follower {}}
let candidate = Node::<Candidate>::from(follower);
```

Now we've gotten the type system on our side! If we don't implement `From` for Follower -> Leader, doing

```rust
let leader = Node::<Leader>::from(follower);
```

will cause a compilation error. Niiiice!










