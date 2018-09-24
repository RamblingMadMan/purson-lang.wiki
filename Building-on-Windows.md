Install MSYS2 using the instructions from the developer website.  
https://www.msys2.org/
  
Run `msys2` and get the required packages:
```bash
pacman -Sy git make cmake mingw-w64-x86_64-toolchain \
mingw-w64-x86_64-gmp mingw-w64-x86_64-mpfr gmp-devel mpfr-devel \
mingw-w64-x86_64-icu icu-devel mingw-w64-x86_64-boost \
mingw-w64-x86_64-readline libreadline-devel \
mingw-w64-x86_64-libffi libffi-devel \
mingw-w64-x86_64-llvm mingw-w64-x86_64-qt5
```

Then follow the generic build instructions in the README.