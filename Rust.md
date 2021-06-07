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