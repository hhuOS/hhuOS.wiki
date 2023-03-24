hhuOS implements a minimal GDB stub, that allows debugging via a serial port. We tested remote debugging on real hardware using a Serial-to-USB converter and a ThinkPad T61, that has a serial port on it's docking station. This article explains, how to start remote debugging with this setup, but should work for other (similar) configurations as well.

1. Connect the computer, that you want to run hhuOS on, to your debugging machine via a serial cable or USB converter.
2. Make sure, that your serial port shows up as a node in `/dev` and you have the appropriate rights to access it. In our case, the file is named `ttyUSB0` and we changed gained access rights using `sudo chown <username>:<username> /dev/ttyUSB0`.
2. Start the IDE of your choice (CLion/VSCode). If your serial port does not show up `/dev/ttyUSB0`, you need to edit the `gdb (serial)` target in your IDE and replace `ttyUSB0` with the name of your serial port.
3. Build the `limine` CMake target. You should now have a file called `hhuOS-limine.iso` in your hhuOS root directory.
4. Create a bootable USB stick with `sudo dd if=hhuOS-limine.iso of=/dev/<device>`.
5. Boot the USB stick on your remote computer. After some messages from the bootloader, you should see a black screen. The system is now waiting for GDB to connect.
6. Set a breakpoint in the first line of code in `GatesOfHell::enter()`.
7. Run the target `gdb (serial)` in your IDE. If everything works, the system should run until it hits the breakpoint in `GatesOfHell::enter()` and you can start debugging.

There a few caveats when debugging on real hardware compared to QEMU:
* The `Step Over` function of your IDE does not work. You can only use single stepping and breakpoints.
* The system cannot be paused at arbitrary times. If you continue without having further breakpoints, it will just run with no way to stop it.