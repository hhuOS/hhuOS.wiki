# Welcome to hhuOS!

<p align="center">
  <img src="https://user-images.githubusercontent.com/7222492/221920962-c8dc57e8-1d55-4849-b7e3-5b4d8fb4bd09.svg">
</p>

<p align="center">
  <a href="https://github.com/hhuOS/hhuOS/actions/workflows/build.yml"><img src="https://github.com/hhuOS/hhuOS/actions/workflows/build.yml/badge.svg"></a>
  <img src="https://img.shields.io/badge/C%2B%2B-20-blue.svg">
  <img src="https://img.shields.io/badge/license-GPLv3-orange.svg">
</p>

## Introduction

hhuOS is a small operating system for the x86-architecture, build for teaching purposes. The main goal of this project is to show, how different aspects of operating systems theory can be implemented and linked together. The system is not aimed to be a fully featured operating system for daily use.

This is a project by the [Operating Systems group](https://www.cs.hhu.de/en/research-groups/operating-systems.html) at the Heinrich Heine University Düsseldorf.

<p align="center">
  <a href="https://www.uni-duesseldorf.de/home/en/home.html"><img src="https://user-images.githubusercontent.com/7222492/221920896-706ace0b-938a-4893-b543-527f087fdcb8.svg" width=300></a>
</p>

## Features

Below, you can find some the features, implemented in hhuOS.

### Multiboot

hhuOS implements the Multiboot standard, making it compatible with a wide range of bootloaders. Bootable images can be build using [GRUB](https://www.gnu.org/software/grub/) or our own bootloader [towboot](https://github.com/hhuOS/towboot).

### Applications

The operating system boots into a simple Unix-like shell, allowing the user to interact with the filesystem and execute other programs. These include a variety of tools, known from other operating system (e.g. `ls`, `cat`, `echo`, etc.), as well as demos and games.

<a href="https://user-images.githubusercontent.com/7222492/222155399-fb127db9-a0d7-40f2-a40e-5e4ad2020d77.png"><img width=49% src="https://user-images.githubusercontent.com/7222492/222155399-fb127db9-a0d7-40f2-a40e-5e4ad2020d77.png"></a>
<a href="https://user-images.githubusercontent.com/7222492/225919999-376e4f7e-0831-4be6-ab63-be743ccdb5e8.png"><img width=49% src="https://user-images.githubusercontent.com/7222492/225919999-376e4f7e-0831-4be6-ab63-be743ccdb5e8.png"></a>
<a href="https://user-images.githubusercontent.com/7222492/222161601-4b0367cd-b080-4165-8c15-d1cf0b2d3b6b.png"><img width=49% src="https://user-images.githubusercontent.com/7222492/222161601-4b0367cd-b080-4165-8c15-d1cf0b2d3b6b.png"></a>
<a href="https://user-images.githubusercontent.com/7222492/222161712-716619c8-3239-4526-99c5-6b300e27328f.png"><img width=49% src="https://user-images.githubusercontent.com/7222492/222161712-716619c8-3239-4526-99c5-6b300e27328f.png"></a>

### Paging

Paging is used to abstract from physical memory. This allows hhuOS to use a Higher half kernel and run each process in its own virtual address space. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/7222492/222152809-4807a24a-47bb-4e85-b6a5-0a2133ea9d33.svg">
</p>

### Processes

Binary files (ELF) can be executed as processes and each process can start multiple concurrent threads. All currently running threads are scheduled by the kernel in a round-robin fashion, using preemptive scheduling.

### User space

hhuOS makes use of x86 protection rings: The kernel itself runs in *Ring 0* with full priviliges, while applications are being executed in *Ring 3*. The kernel exposes functionality to user space applications via system calls. Application developers can make use of a rich library, which offers multiple data structures, access to the filesystem, graphical functionality and the ability to send and receive data via an IPv4 network.

### Filesystem

hhuOS implements a virtual filesystem overlay, which supports mounting physical filesystems to a directory. Currently, only FAT-based filesystems are supported via [FatFs](http://elm-chan.org/fsw/ff/00index_e.html). It is also possible to mount TAR-archives as read-only filesystems. This way, we can ship applications and demo files via an initial ramdisk.

Furthermore, device drivers may add special nodes to the virtual filesystem to expose device functionality. This way, communicating with a device/driver can be done exclusively via file operations.

### Storage

Storage devices are detected by the operating system during the boot process. The storage driver interface is kept simple, allowing developers to focus on the hardware, instead of linking their code to the kernel. Currently, hhuOS includes drivers for IDE HDDs and Floppy disks.

### Network

The kernel implements a UDP/IP stack, which exposes a socket API to user space applications. Users can send and receive datagrams via UDP, or hook into the network stack at other levels (e.g. Ethernet or IPv4) to work with low-level protocols. IPv4 addresses may be assigned to and removed from devices via the `ip` command.

The kernel also offers an interface for network drivers. Currently, a loopback device and the `Realtek RTL8139` are supported.
