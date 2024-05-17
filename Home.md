All the information on how to build SFML's dependencies.

# Building Instructions

Using cmake:
```
git clone this repo ( only git cloning will work )
Git clone each of the sub library in the root folder
The freetype clone will have a folder named freetype, rename it to freetype2
In each of the library directory execute  'git submodule update --init'. Then do this in the root directory.

`mkdir build && cd build`
`cmake ..`

For Mingw Windows : 
`mkdir build && cd build`
`cmake .. -G "MinGW Makefiles"`
```