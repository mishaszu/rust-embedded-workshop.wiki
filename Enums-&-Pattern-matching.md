## Enum
```rust
enum IpAddrKind {
  V4(u8, u8, u8, u8),
  V6(String),
}

fn main() {
  let addr1 = IpAddrKind::V4(222,222,222,222);
  
  match addr1 {
    IpAddrKind::V4(a, b, c, d) => println!("V4: a: {}, b: {}, c: {}, d: {}", a, b, c, d),
    IpAddrKind::V6(s) => println!("V6: {}", s),
  }
}
```