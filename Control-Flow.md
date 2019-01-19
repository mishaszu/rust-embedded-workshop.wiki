## If statement
```rust
if x == 1 {
  println!("It's one!: {}", x);
} else if x == 2 {
  println!("It's two!: {}", x);
} else {
  println!("Something else: {}", x);
}
```

## return from if block
```rust
let x = if y == 1 {
  true
} else {
  false
}; // <- important!
```

## loop
```rust
loop {
  println!("again!");
}
```

```rust
let result = loop {
  counter += 1;
  if counter == 10 {
    break counter * 2;
  }
};
```

## while
```rust
while number != 0 {
  println!("{}!", number);
  number = number - 1;
}
```

## for loop
```rust
let a = [10, 20, 30, 40, 50];
for element in a.iter() {
  println!("the value is: {}", element);
}
```
```rust
for element in 0..5 {
  println!("element: {}", element);
}
```