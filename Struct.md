## struct
```rust
struct User {
    username: String,
    email: String,
    sign_in_count: u64,
    active: bool,
}
```

## impl struct
```rust
impl User {
  fn new(username: String, email: String, sign_in_count: u64, active: bool) -> User {
    User {
      username,
      email,
      sign_in_count,
      active,
    }
  }
}
impl User {
  fn print(&self) {
    println!("user name: {}", self.username);
  }
}