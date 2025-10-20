# 🐵 Monke Interpreter

A tree-walking interpreter for the Monke programming language, written in Go. Monke is a dynamically-typed, expression-oriented language with first-class functions, closures, and rich data structures.

This implementation is based on Thorsten Ball's excellent book [*Writing an Interpreter in Go*](https://interpreterbook.com/).

## Features

### Language Support
- **First-class functions** with closures
- **Dynamic typing** with integers, strings, booleans, arrays, and hashmaps
- **Expression-oriented** - everything returns a value
- **Built-in functions** for common operations
- **Lexical scoping** with proper environment handling

### Interpreter Capabilities
- Interactive REPL (Read-Eval-Print Loop)
- File-based program execution
- Comprehensive error messages
- Full test coverage across all components

## Getting Started

### Prerequisites
- Go 1.16 or higher

### Installation

Clone the repository:
```bash
git clone https://github.com/nameetrajore/monke-interpreter.git
cd monke-interpreter
```

### Running the REPL

Start an interactive session:
```bash
go run main.go
```

You'll be greeted with:
```
Hello <username>! This is the Monke Programming language!
Feel free to type in commands
>>
```

### Running Monke Programs

Execute a Monke program from a file:
```bash
go run main.go program.grr
```

**Supported file extensions:** `.grr`, `.brr`, `.hoot`, `.coo` (because monkeys make sounds!)

## Language Guide

### Variables and Data Types

```javascript
// Integers
let age = 42;

// Strings
let name = "Monke";

// Booleans
let isAwesome = true;

// Arrays
let numbers = [1, 2, 3, 4, 5];
let mixed = [1, "two", true];

// Hashmaps
let person = {"name": "Alice", "age": 24};
```

### Functions

```javascript
// Function definition
let add = fn(a, b) {
  return a + b;
};

// Function call
add(5, 10); // => 15

// Functions are first-class citizens
let applyTwice = fn(f, x) {
  f(f(x))
};

let double = fn(x) { x * 2 };
applyTwice(double, 5); // => 20
```

### Closures

```javascript
let newAdder = fn(x) {
  fn(y) { x + y };
};

let addTwo = newAdder(2);
addTwo(3); // => 5
```

### Control Flow

```javascript
let max = fn(a, b) {
  if (a > b) {
    a
  } else {
    b
  }
};

max(10, 20); // => 20
```

### Arrays and Indexing

```javascript
let arr = [1, 2, 3, 4];
arr[0];  // => 1
arr[3];  // => 4

let nested = [[1, 2], [3, 4]];
nested[1][0];  // => 3
```

### Hashmaps

```javascript
let person = {"name": "Bob", "age": 30};
person["name"];  // => "Bob"

// Array of hashmaps
let people = [
  {"name": "Alice", "age": 24},
  {"name": "Anna", "age": 28}
];

people[0]["name"];  // => "Alice"
people[1]["age"] + people[0]["age"];  // => 52
```

### Built-in Functions

```javascript
// len() - get length of strings, arrays, etc.
len("hello");     // => 5
len([1, 2, 3]);   // => 3

// first() - get first element
first([1, 2, 3]); // => 1

// last() - get last element
last([1, 2, 3]);  // => 3

// rest() - get all but first element
rest([1, 2, 3]);  // => [2, 3]

// push() - add element to array
push([1, 2], 3);  // => [1, 2, 3]

// puts() - print to stdout
puts("Hello, Monke!");
```

## Example Programs

Check out `test.grr` for example code:

```javascript
let f = fn(x) {return x*x;};
f(129037812);

let people = [{"name": "Alice", "age": 24}, {"name": "Anna", "age": 28}];
people[0]["name"];
people[1]["age"] + people[0]["age"];

let getName = fn(person) { person["name"]; };
getName(people[0]);
```

## Development

### Running Tests

```bash
go test ./...
```

### Project Structure

```
monke-interpreter/
├── ast/           # Abstract Syntax Tree definitions
├── evaluator/     # Tree-walking evaluator
├── lexer/         # Tokenization
├── object/        # Runtime object system
├── parser/        # Recursive descent parser
├── repl/          # Read-Eval-Print Loop
├── token/         # Token definitions
└── main.go        # Entry point
```

## Acknowledgments

This interpreter is based on the book [*Writing an Interpreter in Go*](https://interpreterbook.com/) by Thorsten Ball. The book provides an excellent foundation for understanding how interpreters work from the ground up.

## License

This project is an educational implementation created while following the book's guidance.
