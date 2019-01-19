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
```

## struct with generics and lifetime
```rust
struct Point<T> {
  x: T,
  y: T,
}

struct Shape<'a, T> {
  name: &'a str,
  element: T,
}

struct Test<T> {
    element: T,
}

impl<W> Test<W> {
    fn run(&self) -> &W {
        &self.element
    }
}
```

## Tuple struct
```rust
struct Color(u8, u8, u8);
```