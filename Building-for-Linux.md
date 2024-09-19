Since we are creating a native Linux application, we need to build our game to a Linux executable. This requires a few steps to be possible.

## Setting up WSL

This guide is based off of the official documentation, if something goes wrong refer to it as well. https://learn.microsoft.com/en-us/windows/wsl/install

Before getting started, make sure you have the following Visual Studio modules installed (these can be found in the Visual Studio Installer):
1. Desktop development with C++ (make sure CMake is enabled)
2. Game development with C++
3. Linux and embedded development with C++ 

WSL is an emulator for Linux that can be used on Windows. Through this, we can compile to a Linux application using GCC or Clang. To get started:
1. Open your terminal.
2. Install WSL with the following command: `wsl --install -d Ubuntu`. This will install the Ubuntu distro of Linux.
3. After this has finished, reboot your system.
4. After reboot, it should launch the command line and you can fill out some information for username and password.
5. Then we have to run some command so we can successfully work with wsl and compile programs, these are:
```  
sudo apt-get update
sudo apt install cmake gcc ninja-build build-essential gdb vulkan-validationlayers clang llvm lld -y
sudo apt-get install libvulkan-dev libsdl2-dev -y
```
6. You can now return to Visual Studio, and select WSL-GCC-Debug in the configurations drop down. And it will try generate the CMake files, make sure this succeeds.
7. Now select Engine from the startup projects and run it.

This should work correctly. Should it fail immediately, contact Ferri or others familiar.