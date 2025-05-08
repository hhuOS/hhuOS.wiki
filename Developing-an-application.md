This page walks you through the steps of implementing a *Hello world* application for hhuOS.

## Create the source file

Add a new directory called `hello` inside `src/application`. This directory will contain all of the application's source code. Afterward, create a file called `hello.cpp` inside this directory and add the following code:

```
#include <cstdint>

int32_t main(int32_t argc, char *argv[]) {

}
```

## Let CMake know about the application

Create a new directory called `hello` inside `cmake/application`. Inside this directory, create a new file called `CMakeLists.txt` with the following content:

```
cmake_minimum_required(VERSION 3.14)

project(hello)
message(STATUS "Project " ${PROJECT_NAME})

include_directories(${HHUOS_SRC_DIR})

# Set source files
set(SOURCE_FILES
        ${HHUOS_SRC_DIR}/application/hello/hello.cpp)

add_executable(${PROJECT_NAME} ${SOURCE_FILES})

target_link_libraries(${PROJECT_NAME} lib.user.runtime lib.user.base)
```

Afterward, edit `cmake/application/CMakeLists.txt` and add the following line:

```
add_subdirectory(hello)
```

The application will now be compiled, but in order to make it available in hhuOS, it needs to be included in the hard disk image. Edit `cmake/hdd0/CMakeLists.txt` and add the following line to `add_custom_command()`:


```
COMMAND /bin/cp "$<TARGET_FILE:hello>" "${HHUOS_ROOT_DIR}/initrd/bin/hello"
```

In order for CMake to track changes to your application and rebuild the disk image if necessary, add `hello` to the dependencies of `add_custom_command()` and `add_custom_target()`.

## Implement the `main()` method

The application will now be built and can be executed by hhuOS. However, since the `main()` method is still empty, you will not see anything when running your application. The source for printing `Hello, world!` to the console looks like this:

```
#include <cstdint>

#include "lib/util/base/System.h"
#include "lib/util/io/stream/PrintStream.h"

int32_t main(int32_t argc, char *argv[]) {
    Util::System::out << "Hello, world!" << Util::Io::PrintStream::endl << Util::Io::PrintStream::flush;
    return 0;
}
```

## Run the application

See [Build and run hhuOS](https://github.com/hhuOS/hhuOS/wiki/Build-and-run-hhuOS) for instructions on how to run hhuOS using QEMU. Once the system has booted, you can verify that your application has been compiled and is included inside hard disk image by executing `ls /bin`. If all looks fine, simply type `hello` to execute your application. The shell will automatically look for applications inside the `/bin` directory and should find your `hello` binary.

<p align="center">
  <img src="https://user-images.githubusercontent.com/7222492/222188959-1e85ea02-073a-4cac-b356-cddbb7eed367.png">
</p>

## Next steps

hhuOS offers a rich user space library inside `src/lib/util/`, that your application can make use of. Additionally, there are lots of applications already included in `src/application/` that you may use as a base for your own application. For example, see `demo/ant` for a simple graphical application or `dino` and `bug` for games, making use of the game engine in `src/lib/util/game`. Note that for certain parts of the library you may need to add a dependency to `target_link_libraries()` inside your application's `CMakeLists.txt` (e.g `lib.user.game`).

Furthermore, hhuOS has an ANSI C compatible standard library. Software with no further dependencies can easily be ported to hhuOS and some ported software is already available (e.g. Doom, Quake, or ClassiCube).

All applications must link against `lib.user.runtime` and `lib.user.base`, which automatically include `lib.user.async`, `lib.user.hardware`, `lib.user.io` and `lib.user.reflection`.