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