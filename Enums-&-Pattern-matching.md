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

## Option
```rust
let some_value = Some(5);
let some_other_value: Option<String> = None;
```

## Result
```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let f = File::open("hello.txt");

    let f = match f {
        Ok(file) => file,
        Err(error) => match error.kind() {
            ErrorKind::NotFound => match File::create("hello.txt") {
                Ok(fc) => fc,
                Err(e) => panic!("Tried to create file but there was a problem: {:?}", e),
            },
            other_error => panic!("There was a problem opening the file: {:?}", other_error),
        },
    };
}
```