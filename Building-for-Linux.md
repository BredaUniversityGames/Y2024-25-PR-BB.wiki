Since we are creating a native Linux application, we need to build our game to a Linux executable. This requires a few steps to be possible.

## Setting up WSL

This guide is based off of the official documentation, if something goes wrong refer to it as well. https://learn.microsoft.com/en-us/windows/wsl/install

WSL is an emulator for Linux that can be used on Windows. Through this, we can compile to a Linux application using GCC or Clang. To get started:
1. Open your terminal.
2. Install WSL with the following command: `wsl --install -d Ubuntu`. This will install the Ubuntu distro of Linux.
3. After this has finished, reboot your system.
4. After reboot, it should launch the command line and you can fill out some information for username and password.
5. Then we have install some packages so we can successfully work with wsl and compile programs, these are:
```  
sudo apt-get update
sudo apt install cmake ninja-build build-essential gdb vulkan-validationlayers clang llvm lld -y
sudo apt-get install libvulkan-dev libsdl2-dev -y
```
6. In CLion, you must now configure your WSL toolchain, if you have installed WSL correctly it should show up on your CLion toolchain settings.

![image](https://github.com/user-attachments/assets/eacfb30a-a3d2-4e07-b54c-3dee47b1ddc3)

You will need to change the C and C++ compilers to clang and clang++ respectively. The debugger you should use is still GDB though (it works better for Linux than LLDB, contrary to Windows).

7. You can now return to CLion and select ant WSL config in the configurations drop down. And it will try generate the CMake files, make sure this succeeds.

8. Now select Run Engine from the launch configurations and run it.

This should work correctly. Should it fail immediately, contact Ferri or others familiar.