* defined input types
* defined output types
* return value without `;` (*return* works as well)
```rust
fn run(number: i32) -> i32 {
  5
}
```

function with generics
```rust
fn run<T>(x: T) -> T {
  x
}
```

closure from function
```
fn hof_return(a: i32) -> impl Fn(i32) -> i32 {
    move |b| a + b
}
```
closure as parameter
```rust
fn hof_param<T, W>(f: T, x: W) -> W
where
    T: Fn(W) -> W,
{
    f(x)
}
```
