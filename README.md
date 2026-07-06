#### Linux Build

Currently the compiler does not support all the needed features to run natively on linux 😭.

- Passing structs larger then 16bytes is missing.

#### Web Build

**Linux/Mac Build**

```shell
# Rust Compiler will need to be installed
# c-flat compiler setup
git clone https://github.com/c-flat-lang/c-flat.git
cd c-flat
./install.sh # optional but not needed --features wasm-runtime,debug

# project setup
git clone https://github.com/cowboy8625/raylib-6-game-jam.git
cd raylib-6-game-jam
./scripts/setup-web-toolchain.sh
source web/vendor/emsdk/emsdk_env.sh
web/build-raylib-host.sh

# dev cycle
make run-web
```

## Breakout

_play it on the web [here](https://cowboy8625.github.io/raylib-c-flat-brakeout/bin/web/main/)_

### Controls

Keyboard:

- Escape to pause
- Right mouse button starts game

### License

This project sources are licensed under an unmodified zlib/libpng license, which is an OSI-certified, BSD-like license that allows static linking with closed source software. Check [LICENSE](LICENSE) for further details.

_Copyright (c) 2026 cowboy8625_
