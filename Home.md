# Tutorial

## Hello World

A simple variation of the Hello World program:

```
let IO = import("IO");

fn main(){
    IO.output("Hello, " + IO.input() + "!\n");
}
```

Purson is designed to fit many contexts so `IO.output()` is set dynamically.
  
By default it writes to `stdout`.

# Unimplemented/Unfinished Tutorials

## Arrays

```
let IO = import("IO");

fn main(){
    let names = ["John Doe", "Mike Hunt", "Hugh Jaynus"];

    for(name : names)
        IO.output(name + "\n");
}
```