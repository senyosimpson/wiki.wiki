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
