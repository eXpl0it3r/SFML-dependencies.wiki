# MinGW

## Preperations

* Install MinGW-w64
* Install msys2
* `pacman -S autoconf automake libtool`
* `ORG_PATH=${PATH}`

## Opus

1) `cd <PATH-TO>/opus`
2) `PATH="${PATH}:<PATH-TO-X86-COMPILER>/bin"`
3) `./configure --prefix=<PATH-TO>/opus/installx86 --enable-static`
4) `make -j8`
5) `make install`
6) `make clean`
7) `PATH="${ORG_PATH}:<PATH-TO-X64-COMPILER>/bin"`
8) `./configure --prefix=<PATH-TO>/installx64 --enable-static`
9) `make -j8`
10) `make install`