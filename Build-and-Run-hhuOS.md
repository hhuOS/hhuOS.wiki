# Building hhuOS

## Install required dependencies

hhuOS uses CMake with a GCC-toolchain as its build system. CMake 3.14 and GCC 7 or higher are required to build hhuOS. To install the required packages on Ubuntu 20.04 or newer, you can run the following command:

```
sudo apt install cmake make nasm gcc-multilib g++-multilib mtools dosfstools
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

By default, `build.sh` builds a bootable image using the [towboot](https://github.com/hhuOS/towboot) bootloader, which only works on UEFI-systems. You can build a bootable ISO using the [GRUB](https://www.gnu.org/software/grub/) bootloader by passing the `--target grub` to the build script. GRUB works on UEFI-system, as well as older BIOS-based machines.

If you want a build including debug symbols, pass `--type Debug` to the build script.

To clean all build files, run `./build.sh --clean`.

## Advanced run parameters

By default, `run.sh` downloads the latest version of the [EDK II OVMF](https://github.com/tianocore/edk2/tree/master/OvmfPkg) firmware from the [Arch Linux Repositories](https://archlinux.org/packages/extra/any/edk2-ovmf/download) and configures QEMU to boot the towboot image. If you want to emulate a classic x86-BIOS, you can `--bios true` to the run script. To boot the GRUB iso, add the parameter `--file hhuOS.iso`.

For better performance, we recommend using QEMU with KVM enabled. This can be achieved by passing `--machine pc-kvm` to the run script.