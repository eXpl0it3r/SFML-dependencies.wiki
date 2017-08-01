# MinGW

## Preperations

* Install MinGW-w64
* Install msys2
* `pacman -S autoconf automake libtool`
* `ORG_PATH=${PATH}`

## Opus

```
cd <PATH-TO>/opus
PATH="${PATH}:<PATH-TO-X86-COMPILER>/bin"
./configure --prefix=<PATH-TO>/opus/installx86 --enable-static --disable-shared
make -j8
make install-strip
make clean
PATH="${ORG_PATH}:<PATH-TO-X64-COMPILER>/bin"
./configure --prefix=<PATH-TO>/installx64 --enable-static --disable-shared
make -j8
make install-strip
```