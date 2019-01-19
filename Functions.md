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