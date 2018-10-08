# Basic Types
The basic types available are
- `Unit`
- `Bool`
- `Variant`
- `String`
- `Number`
- `Natural`
- `Integer`
- `Rational`
- `Real`

These types are abstract and will be replaced with machine types by the compiler.

# Composite Types
- `Array`
- `Vector`
- `Map`

These types take parameters, like a function.

# Variables
Variables can be declared at any scope and have the following syntax:

#### Mutable
```
var x = 0;
```

#### Immutable
```
let x = 0;
```

#### Uninitialized Mutable:

```
var x: Natural;
```

Where a type is _required_.

# Functions
Functions are first-class citizens in Purson and as such can be defined anywhere (must be defined, not just a declaration) and declared at global scope.

Functions are defined like so:

```
fn f(x) => x^2 + 1; // x squared plus 1
```

Or in procedural style:

```
fn f(x){
    return x^2 + 1;
}
```

Or we can declare a function (without a definition) by omitting the function body:

```
fn h();
```

A fully typed function declaration looks like this:
```
fn f(x: Number) -> Number;
```

# Pattern Matching

Pattern matching can be done in 2 ways, parameter matching or with a `match` statement.

A parameter match:

```
fn pow(x, n) => x * pow(x, n - 1);
fn pow(x, 1) => x;
fn pow(x, 0) => 1;
```

A `match` statement:
```
fn fib(x) => match(x){
    1 => 1,
    0 => 0,
    _ => fib(x-1) + fib(x-2)
};
```