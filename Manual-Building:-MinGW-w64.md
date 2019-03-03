# MinGW

## Preperations

* Install MinGW-w64
* Install msys2
* `pacman -S autoconf automake libtool pkg-config`
* `ORG_PATH=${PATH}`

## Opus

```
cd <PATH-TO>/opus
PATH="${PATH}:<PATH-TO-X86-COMPILER>/bin"
./autogen.sh
./configure --prefix=<PATH-TO>/opus/installx86 --enable-static --disable-shared
make -j8
make install-strip
make clean
PATH="${ORG_PATH}:<PATH-TO-X64-COMPILER>/bin"
./configure --prefix=<PATH-TO>/opus/installx64 --enable-static --disable-shared
make -j8
make install-strip
```

## Opusfile

```
REPO_PATH=<PATH-TO-REPO>
SFML_PATH=<PATH-TO-SFML>
X86_COMPILER_PATH=
cd ${REPO_PATH}/opusfile
PATH="${PATH}:<PATH-TO-X86-COMPILER>/bin"
./autogen.sh
./configure --prefix=${REPO_PATH}/opusfile/installx86 --enable-static --disable-examples --disable-http DEPS_CFLAGS="-L/d/Programming/C++/Contrib/SFML/extlibs/libs-mingw/x86 -I/d/Programming/C++/Contrib/SFML/extlibs/headers -I/d/Programming/C++/Contrib/SFML/extlibs/headers/opus" DEPS_LIBS="-lopus -logg"
make -j8
make install-strip
make clean
PATH="${ORG_PATH}:<PATH-TO-X64-COMPILER>/bin"
./configure --prefix=${REPO_PATH}/opusfile/installx64 --enable-static --disable-examples --disable-http DEPS_CFLAGS="-L/d/Programming/C++/Contrib/SFML/extlibs/libs-mingw/x64 -I/d/Programming/C++/Contrib/SFML/extlibs/headers -I/d/Programming/C++/Contrib/SFML/extlibs/headers/opus" DEPS_LIBS="-lopus -logg"
make -j8
make install-strip
```

## OpenAL Soft

Since we want to use the same DLL for Visual Studio and MinGW, we'll make use of being able to convert *.lib files to *.a files for import libraries.

1. Get a copy of [LIB2A](https://code.google.com/archive/p/lib2a/)
2. Open the VS OpenAL x86 *.lib and *.dll file
3. Click convert
4. Copy the *.a file from the bin/ directory
5. Open the VS OpenAL x64 *.lib and *.dll file
6. Click convert
7. Copy the *.a file from the bin/ directory