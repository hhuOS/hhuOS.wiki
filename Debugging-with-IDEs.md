QEMU supports debugging guest systems via GDB and can be connected to debugging interfaces provided by modern IDEs, such as [CLion](https://www.jetbrains.com/clion/) or [Visual Studio Code](https://code.visualstudio.com/). Before reading this tutorial, you should have read [Build and run hhuOS](https://github.com/hhuOS/hhuOS/wiki/Build-and-run-hhuOS) to be sure, that all required dependencies are installed correctly

## CLion

The hhuOS repository already includes configuration files for CLion, which should be automatically detected, when you open the hhuOS project for the first time.

### Build and run

<a href="https://user-images.githubusercontent.com/7222492/222381652-2381e2be-63cc-4830-b425-5179c41a3a2f.png"><img align="right" width="15%" src="https://user-images.githubusercontent.com/7222492/222381652-2381e2be-63cc-4830-b425-5179c41a3a2f.png"/></a>

After it has finished importing the project, CLion should have automatically configured build targets for each of the CMake subprojects. To build a bootable image, simply choose the `towboot` target (or `limine`, if you want to use a bootable limine ISO) and click the build button (looks like a hammer).

Build information and warning/erros will be shown at the bottom. If all went well, you can now run hhuOS inside QEMU by choosing the `qemu (UEFI)` target (or `qemu (BIOS)`, if you chose `limine` before) and click the run button.

If you made changes to your code, you need to build the `towboot` (or `limine`) target again before running hhuOS. The first build might take a long time (up to a few minutes, depending on your hardware), but subsequential builds will only re-compile changed files and thus be much faster.

### Debugging

To configure the debugger, choose `Run` -> `Edit configurations` in the top menu and select the `qemu-gdb (UEFI)` or `qemu-gdb (BIOS)` (located inside `Remote GDB`) in the window, that just opened. Make sure that *'target remote' args* is set to `localhost:1234` and *Symbol file* points to `cmake-build-debug/bin/system`.

<p align="center">
  <a href="https://user-images.githubusercontent.com/7222492/222386397-72633c74-d5ce-414d-b639-7fea5ea1d5cf.png"><img src="https://user-images.githubusercontent.com/7222492/222386397-72633c74-d5ce-414d-b639-7fea5ea1d5cf.png" width=60%></a>
</p>

<a href="https://user-images.githubusercontent.com/7222492/222387684-1d808c33-c9ad-4855-ac97-4a98377708d7.png"><img align="right" width="30%" src="https://user-images.githubusercontent.com/7222492/222387684-1d808c33-c9ad-4855-ac97-4a98377708d7.png"/></a>

Now click the `+`-sign below `Before launch` and choose `Run External Tool`. Add a new tool named `qemu-gdb (UEFI)` and let *Program* point to `run.sh` inside your project directory, *Arguments* to `--debug 1234` and *Working directory* to your project directory.

Repeat this procedure for `qemu-gdb (BIOS)`, but set *Arguments* to `--bios true --file hhuOS-limine.iso --debug 1234`.

You can now run hhuOS with a debugger attached, by choosing the `qemu-gdb (UEFI)` (or `qemu-gdb (BIOS)`) target and click the debugger symbol (looks like a bug).

<br>

## Visual Studio Code

<a href="https://user-images.githubusercontent.com/7222492/222393405-70475fa6-13ec-4e8b-bfe2-26427a274218.png"><img align="right" width="30%" src="https://user-images.githubusercontent.com/7222492/222393405-70475fa6-13ec-4e8b-bfe2-26427a274218.png"/></a>

Before opening the hhuOS project folder in Visual Studio Code, make sure you have the `C/C++` and `CMakeTools` extensions installed. Depending on your use case, it might also be useful to install the `Hex Editor` and `x86 and x86_64 Assembly` extensions.

After Visual Studio Code has imported the project, you should have a CMake menu on the left, listing all buildable targets. As with CLion, you can choose `towboot` or `limine` to build bootable images.

To start a debugging session, simply execute the `qemu-gdb (UEFI)` or `qemu-gdb (BIOS)` task in the `Run and Debug` menu.
If you get a warning message as in the image below, simply click `Debug Anyway` and make sure to enable `Remember my choice for this task`, so that it will not appear in future debugging sessions.
<a href="https://user-images.githubusercontent.com/7222492/225916476-636ee8ae-ddb2-4c7a-8300-a40dcfc9cc15.png"><img align="left" width="50%" src="https://user-images.githubusercontent.com/7222492/225916476-636ee8ae-ddb2-4c7a-8300-a40dcfc9cc15.png"/></a>