## Install required dependencies

hhuOS uses CMake with a GCC-toolchain as its build system. CMake 3.14 and GCC 7 or higher are required to build hhuOS. To install the required packages on Ubuntu 22.04 or newer, you can run the following command:

```
sudo apt install cmake make nasm gcc-multilib g++-multilib python3 python3-distutils dosfstools mtools xorriso zstd unzip wget
```

## Initialize submodules

The hhuOS repository uses submodules for some of its drivers. After cloning the repository, you need to initialize these submodules:

```
git submodule init
git submodule update
```

## Build and run hhuOS

To make building and running hhuOS easier, two scripts are included (`build.sh` and `run.sh`). To quickly test hhuOS using QEMU, you can run both scripts consecutively:

```
./build.sh
./run.sh
```

Be sure to install QEMU and the required packages to emulate x86-architectures via QEMU, before executing `run.sh`

## Advanced build parameters

By default, `build.sh` builds a bootable image using the [towboot](https://github.com/hhuOS/towboot) bootloader, which only works on UEFI-systems. You can build a bootable ISO using [limine](https://limine-bootloader.org/) or [GRUB](https://www.gnu.org/software/grub/) as bootloader by passing `--target limine` or `--target grub` to the build script. Both bootloaders work work on UEFI-systems, as well as older BIOS-based machines. If you want to use GRUB, make sure you have the packages `grub-pc-bin` and `grub-efi-ia32-bin` installed (on Ubuntu 22.04).

If you want a build including debug symbols, pass `--type Debug` to the build script.

To clean all build files, run `./build.sh --clean`.

## Advanced run parameters

By default, `run.sh` downloads the latest nightly build of the [EDK II OVMF](https://github.com/tianocore/edk2/tree/master/OvmfPkg) firmware, provided by [retrage](https://retrage.github.io/edk2-nightly/) and configures QEMU to boot the towboot image. If you want to emulate a classic x86-BIOS, you can pass `--bios true` to the run script. To boot a limine iso, add the parameter `--file hhuOS-limine.iso`.

When running with `--bios true`, hhuOS can take advantage of *BIOS calls*, allowing it to change display resolutions. This is supported by all games and demos. For example, to run Bug Defender with 640x480 pixels and 16 bit color depth, execute `bug -r 640x480@16`. A full list of supported resolutions can be obtained from `/device/lfb`. Simply use `cat` or `head` to read the file in the shell.