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
sudo apt update
sudo apt install cmake ninja-build build-essential gdb vulkan-validationlayers clang llvm libsdl2-dev -y
```
6. The vulkan-sdk package is necessary but is not available by default on the apt database. We have to add it manually, in reference to [the vulkan installation guide](https://vulkan.lunarg.com/doc/view/latest/linux/getting_started_ubuntu.html#:~:text=Your%20Ubuntu%20development%20and%20host%20systems%20must%20meet%20specific%20hardware)

```  
wget -qO- https://packages.lunarg.com/lunarg-signing-key-pub.asc | sudo tee /etc/apt/trusted.gpg.d/lunarg.asc
sudo wget -qO /etc/apt/sources.list.d/lunarg-vulkan-jammy.list http://packages.lunarg.com/vulkan/lunarg-vulkan-jammy.list
sudo apt update
sudo apt install vulkan-sdk
```

If you are running Ubuntu 24.04 (Noble Numbat) you will need to add to the noble database and not Jammy (instructions in the link above).

7. In CLion, you must now configure your WSL toolchain, if you have installed WSL correctly it should show up on your CLion toolchain settings.
You will need to make sure the C and C++ compilers to are clang and clang++ respectively and GDB as the debugger (this is fine as on Linux, GDB is compatible with clang built executables).

![image](https://github.com/user-attachments/assets/30711a00-b265-4635-9c92-3cb68ad1d05f)

8. You can now return to CLion and select a WSL config in the configurations drop down. It will try generate the CMake files, make sure this succeeds.

9. Now select Run Engine from the launch configurations and run it.

This should work correctly. Should it fail immediately, contact Ferri or others familiar.