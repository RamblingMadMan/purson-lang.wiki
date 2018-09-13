Modules are an archive of compiled Purson sources. Module names correspond to their source name.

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