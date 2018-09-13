Modules are defined by their directory structure. Module names correspond to directories.
  
An example module would have a structure like so:
```
\ MyModule
    main.pur
```
If `main.pur` contained:
```
export fn sq(x) => x^2;
```

Then to use the module, in another module we would write:
```
let MyModule = import("MyModule");

fn g(x) => MyModule.sq(x) + 2;
```