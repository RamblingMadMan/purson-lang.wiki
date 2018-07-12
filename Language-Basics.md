# Variables
Variables can be declared at any scope and have the following syntax:

```
var x = 0;
```

or for uninitialized variables:

```
var x: int;
```

# Functions
Functions are first-class citizens in Purson and as such can be defined anywhere (must be defined, not just a declaration) and declared at global scope.

Functions are defined like so:

```
fn f(x) => x * x;
```

Or in procedural style:

```
fn f(x){
    return x * x;
}
```

Or we can declare a function (without a definition) by omitting the function body:

```
fn h();
```