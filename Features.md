

## Integrated debugging commands
Cosmopolitan binaries can use debug tools integrated in the executable when you pass theses commands:

`--strace`: will print the system calls made by the executable. More [info](https://www.man7.org/linux/man-pages/man1/strace.1.html).

`--ftrace`: will analyze and debug kernel activities, offering functions such as latency tracing and event tracing to identify and address performance issues and understand specific kernel behaviors. More [info](https://www.kernel.org/doc/html/latest/trace/ftrace.html).

## "Rust-like" memory safety
Cosmopolitan libc added in this [commit](https://github.com/jart/cosmopolitan/commit/1ff9ab95acf0b97294dae635ad8f90a17439c697) a memory hardening feature when a binary is compiled with `MODE=dbg`. This means that your applications can, at runtime, detect memory errors when in debug mode. For more context [this commit message](https://github.com/jart/cosmopolitan/commit/00611e9b06be11e8af3a05c5d60878377aa2b0bd) can also be read.

## Systems and CPU arch supported
| Platform        | x86_64      | x86 | arm64    |
| :---            | ---:        | ---:| ---:     | 
| Linux           | &#x2713;    | -   | &#x2713; |
| Windows         | &#x2713;    | -   | -        |
| Mac OS X        | &#x2713;    | -   | &#x2713; |
| OpenBSD         | &#x2713;    | -   | -        |
| FreeBSD         | &#x2713;    | -   | &#x2713; |
| NetBSD          | &#x2713;    | -   | -        |

