Modules are an archive of compiled Purson sources. Modules always have one main source file .

# Creating Modules
Just invoke the compiler with the module output type.
```bash
purson-comp -t module MyModule.pur
```

And put the output module somewhere your other modules can find it.

An example module with the source `MyModule.pur`:
```
export fn sq(x) => x^2;
```

Could be used in another module like this:
```
let MyModule = import("MyModule");

fn g(x) => MyModule.sq(x) + 2;
```

# Dynamic Module Loading

The module `import` function takes a `String` argument for this purpose. Functions using `import` of modules not statically-resolvable by the compiler will be marked impure/stateful.
  
If a h4x0r wanted to load a module he just JIT-compiled to disk he could write the following
```
fn updateHax();
fn loadHax() => import("/home/h4x0r/hax/Hax.pur");
fn main(){
    updateHax();
    let Hax = loadHax();
    Hax.hack("NSA.mainframe.ip");
}
```