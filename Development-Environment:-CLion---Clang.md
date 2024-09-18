# Setting up IDE - CLion

Install CLion from their website: [Link](https://www.jetbrains.com/clion/)
You will also have to signup and activate your student license unless you feel like paying.

After cloning the repository, you should open the root folder inside CLion.
You should see a menu popup for configuring CMake. Remove the default `Debug` configuration and enable the presets for all the other ones.

[IMAGE HERE]

TODO: add step for copying run configurations for WSL and Windows

# Downloading and Installing LLVM

Download the LLVM Windows Installer on GitHub: [Link](https://github.com/llvm/llvm-project/releases/tag/llvmorg-18.1.8)
Make sure that you add clang to your PATH variable so that you can invoke it from the command line.

Make sure that clang and lldb (debugger) can be invoked from the command line: `clang --version` `lldb --version`
After that you will need to setup up your toolset inside of CLion.

Add a new System toolset under the Settings dropdown. Type `clang` as your C Compiler and `clang++` as your C++ compiler and set Bundled LLDB as your debugger instead of GDB (you can leave the generator field empty). 

[IMAGE HERE]

After that, you should be able to configure, build and run the project.



