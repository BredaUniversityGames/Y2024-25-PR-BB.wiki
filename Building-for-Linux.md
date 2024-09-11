Since we are creating a native Linux application, we need to build our game to a Linux executable. This requires a few steps to be possible.

## Setting up WSL

This guide is based off of the official documentation, if something goes wrong refer to it as well. https://learn.microsoft.com/en-us/windows/wsl/install

WSL is an emulator for Linux that can be used on Windows. Through this we can compile to a Linux application using GCC or Clang. To get started:
1. Open your terminal.
2. Install WSL with the following command: `wsl --install -d Ubuntu`. This will install the Ubuntu distro of Linux.
3. After this has finished, reboot your system.