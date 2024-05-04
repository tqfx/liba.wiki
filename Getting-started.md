# Getting started

Please install any of the following C/C++ compilers:

- [gcc](https://gcc.gnu.org)
- [clang](https://clang.llvm.org)
- [msvc](https://visualstudio.microsoft.com/visual-cpp-build-tools)
- [tcc](https://bellard.org/tcc)

First obtain the source code, you can choose to use git to clone or download the compressed package.

```
git clone https://github.com/tqfx/liba
cd liba
```

```
curl -LOC- https://github.com/tqfx/liba/archive/main.zip
unzip main.zip
cd liba-main
```

# C

## cmake

If you use cmake, you need at least 2.8.12 installed.

### Installation

```sh
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$PREFIX -DBUILD_TESTING=0
cmake --build . --target install
```

### Demonstration

├──[CMakeLists.txt](https://github.com/tqfx/liba/blob/main/example/CMakeLists.txt)<br>
└──[main.c](https://github.com/tqfx/liba/blob/main/example/main.c)

```sh
mkdir build
cd build
cmake ..
cmake --build .
```

## meson

### Installation

```
meson setup build --prefix=$PREFIX
meson install -C build
```

## xmake

### Installation

```
xmake f
xmake
xmake i -o $PREIFX
```

## conan with cmake

### Installation

```sh
conan export .
```

### Demonstration

├──[CMakeLists.txt](https://github.com/tqfx/liba/blob/main/example/CMakeLists.txt)<br>
└──[conanfile.txt](https://github.com/tqfx/liba/blob/main/example/conanfile.txt)<br>
└──[main.c](https://github.com/tqfx/liba/blob/main/example/main.c)

```
conan install . -of build -b missing
cmake --preset conan-release
cmake --build --preset conan-release
```

## vcpkg with cmake

### Installation

```sh
mkdir build
cd build
cmake .. -DLIBA_VCPKG=1
cp -r vcpkg/* path/to/vcpkg
```

### Demonstration

├──[CMakeLists.txt](https://github.com/tqfx/liba/blob/main/example/CMakeLists.txt)<br>
└──[main.c](https://github.com/tqfx/liba/blob/main/example/main.c)<br>
└──[vcpkg.json](https://github.com/tqfx/liba/blob/main/example/vcpkg.json)

```
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=path/to/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build .
```

## autoconf

```sh
curl -LOC- https://github.com/tqfx/liba/releases/download/0.1.12/liba-0.1.12.tar.gz
tar -xf liba-0.1.12.tar.gz
cd liba-0.1.12
```

### Installation

```
./configure --prefix=$PREFIX
make install
```

# Java

## Install using cmake

```sh
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$PREFIX -DBUILD_TESTING=0 -DLIBA_JAVA=1
cmake --build . --target install
```

## Install using meson

```sh
meson setup build --prefix=$PREFIX -Djava=$JAVA_HOME
meson install -C build
```

## Install using xmake

```sh
xmake f --liba-java=y
xmake
xmake i -o $PREFIX
```

## Demonstration

├──[example.java](https://github.com/tqfx/liba/blob/main/example/java/example.java)<br>
└──[manifest](https://github.com/tqfx/liba/blob/main/example/java/manifest)

```sh
cp $PREFIX/lib/jni/* .
cp $PREFIX/share/java/liba.jar .
javac -cp liba.jar example.java
jar -cfem example.jar example manifest example.class liba.*
java -jar example.jar
```

# JavaScript

# npm

### Installation

```sh
npm i @tqfx/liba
```

### Demonstration

├──[index.js](https://github.com/tqfx/liba/blob/main/example/index.js)<br>
└──[package.json](https://github.com/tqfx/liba/blob/main/example/package.json)

```sh
node .
```

# Lua

## luarocks

### Installation

#### release

```sh
luarocks install liba
```

#### latest

```sh
luarocks install liba --dev
```

### Demonstration

└──[main.lua](https://github.com/tqfx/liba/blob/main/example/main.lua)

```sh
lua main.lua
```

## cmake

```sh
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$PREFIX -DBUILD_TESTING=0 -DLIBA_LUA=1 -DLua_FIND_VERSION=5.1
cmake --build . --target install
```

## meson

```sh
meson setup build --prefix=$PREFIX -Dlua=lua5.1
meson install -C build
```

## meson

```sh
xmake f --liba-lua=lua5.1
xmake
xmake i -o $PREFIX
```

# Python

## pip

### Installation

#### release

```sh
export LIBA_OPENMP=1
pip install liba
```

#### latest

```sh
export LIBA_OPENMP=1
pip install git+https://github.com/tqfx/liba
```

### Demonstration

└──[main.py](https://github.com/tqfx/liba/blob/main/example/main.py)

```sh
python main.py
```

# QuickJS

## cmake

## Install using cmake

```sh
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$PREFIX -DBUILD_TESTING=0 -DLIBA_QUICKJS=1
cmake --build . --target install
```

## Install using meson

```sh
meson setup build --prefix=$PREFIX -Dquickjs=path/to/quickjs
meson install -C build
```

## Install using xmake

```sh
xmake f --liba-quickjs=y
xmake
xmake i -o $PREFIX
```

## Demonstration

```sh
cp $PREFIX/lib/quickjs/liba.so .
```

├──[main.js](https://github.com/tqfx/liba/blob/main/example/main.js)<br>
└──liba.so

```sh
qjs main.js
```

# Rust

## cargo

### Installation

#### release

```sh
cargo add liba
```

#### latest

```sh
cargo add --git https://github.com/tqfx/liba
```

### Demonstration

├──[Cargo.toml](https://github.com/tqfx/liba/blob/main/example/Cargo.toml)<br>
└──[src/main.rs](https://github.com/tqfx/liba/blob/main/example/src/main.rs)

```
cargo run
```
