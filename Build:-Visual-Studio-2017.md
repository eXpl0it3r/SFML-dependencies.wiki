*Also applies to other Visual Studio versions.*

## OGG

1) Open `ogg/win32/VS2010/libogg_static.sln`
2) Convert solution to VS2017
3) Select the `Release` solution configuration
4) Select the `Win32` solution platform
5) Build the `libogg_static` target
6) Select the `x64` solution platform
7) Build the `libogg_static` target

## Vorbis

1) Open `vorbis/win32/VS2010/vorbis_static.sln`
2) Convert solution to VS2017
3) Select the `Release` solution configuration
4) Select the `Win32` solution platform
5) Build the `libvorbisfile` target
6) Select the `x64` solution platform
7) Build the `libvorbisfile` target

## FLAC

1) Open `flac/FLAC.sln`
2) Convert solution to VS2017
3) Select the `Release` solution configuration
4) Select the `Win32` solution platform
5) Add `..\..\..\ogg\include` to `C/C++ > Additional Include Directory`
6) Build the `libFLAC_static` target
7) Select the `x64` solution platform
8) Add `..\..\..\ogg\include` to `C/C++ > Additional Include Directory`
9) Build the `libFLAC_static` target

## Opus

1) Open `opus/win32/VS2015/opus.sln`
2) Convert solution to VS2017
3) Select the `Release` solution configuration
4) Select the `Win32` solution platform
5) Build the `opus` target
6) Select the `x64` solution platform
7) Build the `opus` target

## Opusfile

1) Open `opusfile/win32/VS2010/opusfile.sln`
2) Convert solution to VS2017
3) Select the `Release` solution configuration
4) Select the `Win32` solution platform
5) Build the `opus` target
6) Open the `Configuration Manager`
7) Change the active solution platform to `x64`
8) Create the `<New...>` platform called `x64` for `opusfile`
9) Select the `x64` solution platform
10) Build the `opus` target

## libjpeg-turbo

This build uses JOM and NASM, make sure they are available on your system.

1) Open a `x86 Native Tools Command Prompt for VS 2017`
2) Navigate to the `<PATH-TO>/libjpeg-turbo` directory
3) Run `cmake-gui` in the command prompt
4) Select `<PATH-TO>/libjpeg-turbo` as source directory
5) Select `<PATH-TO>/libjpeg-turbo/build` as build directory
6) Select `NMake Makefiles JOM` as generator
7) Set `CMAKE_BUILD_TYPE` to `Release`
8) Set `CMAKE_INSTALL_PREFIX` to `<PATH-TO>/libjpeg-turbo/install/x86`
9) Make sure `NASM` is set correctly
10) Uncheck `ENABLE_SHARED`
11) Check `WITH_JPEG8`
12) Uncheck `WITH_TURBOJPEG`
13) Click `Generate`
14) In the command prompt run `cd build` then `jom install -j8`
15) Delete the cache in CMake
16) Close CMake and the command prompt
17) Open a `x64 Native Tools Command Prompt for VS 2017`
18) Navigate to the `<PATH-TO>/libjpeg-turbo` directory
19) Run `cmake-gui` in the command prompt
20) Select `<PATH-TO>/libjpeg-turbo` as source directory
21) Select `<PATH-TO>/libjpeg-turbo/build` as build directory
23) Select `NMake Makefiles JOM` as generator
24) Set `CMAKE_BUILD_TYPE` to `Release`
25) Set `CMAKE_INSTALL_PREFIX` to `<PATH-TO>/libjpeg-turbo/install/x64`
26) Make sure `NASM` is set correctly
27) Uncheck `ENABLE_SHARED`
28) Check `WITH_JPEG8`
29) Uncheck `WITH_TURBOJPEG`
30) Click `Generate`
31) In the command prompt run `cd build` then `jom install -j8`

## Freetype2

1) Open a `x86 Native Tools Command Prompt for VS 2017`
2) Navigate to the `<PATH-TO>/freetype2` directory
3) Run `cmake-gui` in the command prompt
4) Select `<PATH-TO>/freetype2` as source directory
5) Select `<PATH-TO>/freetype2/build` as build directory
6) Select `NMake Makefiles JOM` as generator
7) Set `CMAKE_BUILD_TYPE` to `Release`
8) Set `CMAKE_INSTALL_PREFIX` to `<PATH-TO>/freetype2/install/x86`
9) In the command prompt run `cd build` then `jom install -j8`
10) Delete the cache in CMake
11) Close CMake and the command prompt
12) Open a `x64 Native Tools Command Prompt for VS 2017`
13) Navigate to the `<PATH-TO>/freetype2` directory
14) Run `cmake-gui` in the command prompt
15) Select `<PATH-TO>/freetype2` as source directory
16) Select `<PATH-TO>/freetype2/build` as build directory
17) Select `NMake Makefiles JOM` as generator
18) Set `CMAKE_BUILD_TYPE` to `Release`
19) Set `CMAKE_INSTALL_PREFIX` to `<PATH-TO>/freetype2/install/x64`
20) In the command prompt run `cd build` then `jom install -j8`

## OpenAL Soft

1) Open a `x86 Native Tools Command Prompt for VS 2017`
2) Navigate to the `<PATH-TO>/openal-soft` directory
3) Run `cmake-gui` in the command prompt
4) Select `<PATH-TO>/openal-soft` as source directory
5) Select `<PATH-TO>/openal-soft/build` as build directory
6) Select `NMake Makefiles JOM` as generator
7) Set `CMAKE_BUILD_TYPE` to `Release`
8) Set `CMAKE_INSTALL_PREFIX` to `<PATH-TO>/openal-soft/install/x86`
9) Uncheck `ALSOFT_TESTS`
10) Uncheck `ALSOFT_UTILS`
11) Uncheck `ALSOFT_EXAMPLES`
12) Check `FORCE_STATIC_VCRT`
13) In the command prompt run `cd build` then `jom install -j8`
14) Delete the cache in CMake
15) Close CMake and the command prompt
16) Open a `x64 Native Tools Command Prompt for VS 2017`
17) Navigate to the `<PATH-TO>/openal-soft` directory
18) Run `cmake-gui` in the command prompt
19) Select `<PATH-TO>/openal-soft` as source directory
20) Select `<PATH-TO>/openal-soft/build` as build directory
21) Select `NMake Makefiles JOM` as generator
22) Set `CMAKE_BUILD_TYPE` to `Release`
23) Set `CMAKE_INSTALL_PREFIX` to `<PATH-TO>/openal-soft/install/x64`
24) Uncheck `ALSOFT_TESTS`
25) Uncheck `ALSOFT_UTILS`
26) Uncheck `ALSOFT_EXAMPLES`
27) Check `FORCE_STATIC_VCRT`
28) In the command prompt run `cd build` then `jom install -j8`

## STB

`stb_image` and `stb_image_write` are header-only libraries, there's nothing to build.
