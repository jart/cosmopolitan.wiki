# QuickJS JavaScript Engine

The [`third_party/quickjs`](https://github.com/jart/cosmopolitan/tree/master/third_party/quickjs) folder in the repo contains a copy of the [QuickJS JavaScript Engine](https://bellard.org/quickjs/) source code.

## Build Instructions

```sh
git clone https://github.com/jart/cosmopolitan && cd cosmopolitan
build/bootstrap/make.com o//third_party/quickjs/qjs.com
./o/third_party/quickjs/qjs.com
```

## Documentation

- [Official documentation](https://bellard.org/quickjs/quickjs.html)
  - [Mirrored in the repo](https://github.com/jart/cosmopolitan/tree/master/third_party/quickjs/doc)
- [TypeScript declarations for the QuickJS runtime](https://github.com/stellartux/quickjs-types)