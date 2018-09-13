Modules are compiled Purson. Module names correspond to their source name.
  
An example module `MyModule.pur` with the contents:
```
export fn sq(x) => x^2;
```

Could be used in another module like this:
```
let MyModule = import("MyModule");

fn g(x) => MyModule.sq(x) + 2;
```