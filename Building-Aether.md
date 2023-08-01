# Linux

# Windows

## Provided scripts

Aether's repository contains Powershell scripts that should download and build Aether and its dependencies automatically, both for MinGW and VS2022. You'll find them in contribs/build_mingw and contribs/build_vs2022:

1. Download a compiler, either [MinGW64 through MSYS2](https://www.msys2.org/), or [Visual Studio 2022](https://visualstudio.microsoft.com/en/vs/community/)

2. Drop the relevant scripts into a directory

3. Run the script to build the dependencies

4. Run the script to build Aether

## Step by step

If you want to build the various libraries by yourself, the best practice is to look at each library documentation. However, here is a quick summary on Windows with MinGw.

### FFTW

It is advised to download the prebuilt binaries and use them as is, the building process is pretty convoluted.

### Lua

See https://www.lua.org/manual/5.4/readme.html

Otherwise first decompress the sources, and go to the Lua main directory.

Invoke `mingw32-make mingw` to start building the library. The dll file will be built in the src directory.

### zlib

Uncompress the sources, and create `cmake_build` and `cmake_install` directories, for convenience. Launch CMake, set it to the zlib main directory, and set the cache directory to the cmake_build directory. Run the Configure for MinGW.

Set the `CMAKE_BUILD_TYPE` to `release` and `CMAKE_INSTALL_PREFIX` to the `cmake_install` directory. Delete the `INSTALL_X` entries and run Configure again to update the various paths, and Generate.

Go to the `cmake_build` directory, and run `mingw32-make` and `mingw32-make install` successively.

### libpng

Uncompress the sources, and create `cmake_build` and `cmake_install` directories, for convenience. Launch Cmake, set it to the libpng main directory, and set the cache directory to the `cmake_build` directory. Run the Configure for MinGW.

Set the `CMAKE_BUILD_TYPE` to `release` and `CMAKE_INSTALL_PATH` to the `cmake_install` directory.

Go to the `cmake_build` directory, and run `mingw32-make` and `mingw32-make install` successively.

### FreeType

The procedure is essentially the same as for libpng above.

However, if any of the `BZIP2`, `HarfBuzz`, `PNG` or `ZLIB` fields are somehow autocompleted by CMake, make them blank to avoid linking issue, as we are not using them together with Freetype.

### wxWidgets

Inspired by https://wiki.wxwidgets.org/Compiling_wxWidgets_with_MinGW

Unzip the sources, and go to the `build\msw` directory.

Edit the `config.gcc` file to make sure that `SHARED` is set to 1 and `BUILD` to `release`.

Odds are the `setup.h` is not set properly, so first invoke `mingw32-make -f makefile.gcc setup_h`.

You can then start building the library with `mingw32-make -f makefile.gcc -jX`, where X is the number of threads you want to use (typically 8 on an i7 for instance).

Once this is done, copy content of the include directory to someplace. There, copy the content found in `lib/gcc_dll`. You will be asked to overwrite some file, accept.