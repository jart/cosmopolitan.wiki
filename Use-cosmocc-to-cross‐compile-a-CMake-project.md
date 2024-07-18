We know [how to compile an Autotools project using `cosmocc`](https://github.com/jart/cosmopolitan/tree/master/tool/cosmocc#building-open-source-software) but how do you compile a CMake project with `cosmocc`?

Here's an example project:

<div><code>main.c</code></div>

```c
#include <stdio.h>

int main() {
    puts("Hello world!");
    return 0;
}
```

<div><code>CMakeLists.txt</code></div>

```cmake
cmake_minimum_required(VERSION 3.29)
project(hello-world LANGUAGES C)
add_executable(hello-world main.c)
```

You can _almost_ just do `CC=cosmocc cmake ...` and call it day. Almost. But not quite! 😉 There are some other CMake settings you need to set to get things to work well with `cosmocc`.

<table><td>

```sh
ASM="cosmocc" \
CC="cosmocc" \
CXX="cosmoc++" \
cmake \
  -DCMAKE_SYSTEM_NAME="Linux" \
  -DCMAKE_SYSTEM_PROCESSOR="" \
  -DCMAKE_AR="$(command -v cosmoar)" \
  -DCMAKE_RANLIB="" \
  -B build
```

<tr><td>

```
-- The C compiler identification is GNU 12.3.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /somewhere/cosmocc/bin/cosmocc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Configuring done (2.9s)
-- Generating done (0.0s)
-- Build files have been written to: /somewhere/hello-world/build
```

</table>

**Do I have to specify `CMAKE_SYSTEM_NAME` and `CMAKE_SYSTEM_PROCESSOR`?** Yes. They configure some CMake variables like what the static library suffix is (`.a`) and other magic✨ stuff.

**Why `CMAKE_SYSTEM_NAME="Linux"` when there's `CMAKE_SYSTEM_NAME="Generic"`?** Using `Generic` would be ideal &mdash; it is <code>unknown-<u><i>unknown</i></u>-cosmo</code> after all &mdash; but `Generic` just _doesn't work_ with `cosmocc` for some reason. 🤷‍♀️

**Why not `CMAKE_SYSTEM_PROCESSOR="unknown"`?** `if(CMAKE_SYSTEM_PROCESSOR)` is used in CMake internals so we use an empty string.

**Why does `CMAKE_AR` need to be an absolute path?** Unfixed issue. https://gitlab.kitware.com/cmake/cmake/-/issues/18087

**Why does `CMAKE_RANLIB` need to be set if it's just set to an empty string?** To stop CMake using `ranlib`. `cosmocc` doesn't have a `cosmoranlib`.

**Why can't we do `AR="cosmoar"` like `CC` and `CXX`?** Unfixed issue. https://gitlab.kitware.com/cmake/cmake/-/issues/18712

Now that the project is configured with all the compiler settings and other magic✨ we can run the build step:

<table><td>

```sh
cmake --build build
```

<tr><td>

```
[ 50%] Building C object CMakeFiles/hello-world.dir/main.c.o
[100%] Linking C executable hello-world
[100%] Built target hello-world
```

</table>

You just made a binary that can be run on Windows 10 x86-64 PCs, M1 MacBooks, Arm 64-bit Linux desktops, and more! 🥳

<sup>On Windows you need to rename it to `.exe` or `.com` to execute it.</sup>

<table>
<thead><th>Linux & macOS<th>Windows
<tbody><td>

```sh
./build/hello-world     
```

<td>

```pwsh
mv ./build/hello-world ./build/hello-world.exe     
./build/hello-world.exe
```

<tr><td>

```
Hello world!
```

<td>

```
Hello world!
```

</table>