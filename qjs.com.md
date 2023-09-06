# QuickJS JavaScript Engine
[QuickJS](https://bellard.org/quickjs/) is a small and embeddable JavaScript engine. It comes with an interactive command-line interface with contextual colorization.

The source code for `qjs.com` can be found in the [`third_party/quickjs`](https://github.com/jart/cosmopolitan/tree/master/third_party/quickjs) folder.

## Build Instructions
```sh
git clone https://github.com/jart/cosmopolitan && cd cosmopolitan
build/bootstrap/make.com o//third_party/quickjs/qjs.com
./o/third_party/quickjs/qjs.com
```

## Usage Examples
Run and test the interpreter:
```

## Documentation
- [Official documentation](https://bellard.org/quickjs/quickjs.html)
  - [Mirrored in the repo](https://github.com/jart/cosmopolitan/tree/master/third_party/quickjs/doc)
- [TypeScript declarations for the QuickJS runtime](https://github.com/stellartux/quickjs-types)