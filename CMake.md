## CMake directory structure

hhuOS uses CMake as its build system. Each `.cpp`-file is explicitly listed in one of the CMake configuration files in the directory `cmake/`. The structure of this directory resembles the structure of the `src/` directory.

## Adding source files

Each new `.cpp`-file needs to be added in the appropriate `CMakeLists.txt`. For example, if you are developing a network driver for `Novell NE2000` compatible cards, your code is probably located in `src/device/network/ne2000/Ne2000.cpp`. For CMake to include your driver into the next build, edit `cmake/device/network/CMakeLists.txt` and append the line `${HHUOS_SRC_DIR}/device/network/ne2000/Ne2000.cpp` to `target_sources`.

## Adding directories

If you extend hhuOS with new features, you may need to add whole new directories to the source directory tree. In this case, it is appropriate to also create corresponding directories with `CMakeLists.txt` in `cmake/`. Inside these files, let CMake know about your source files via `target_sources` as described above. Additionally you need to call `add_subdirectory()` inside your parent `CMakeLists.txt`, so that CMake includes your new directories.