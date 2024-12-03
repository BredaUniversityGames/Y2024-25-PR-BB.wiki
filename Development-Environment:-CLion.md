## Install CLion

Install CLion from their website: [Link](https://www.jetbrains.com/clion/)

You will also have to signup and activate your student license unless you feel like paying.

After cloning the repository, you should open the root folder inside CLion.
You should see a menu popup for configuring CMake. Remove the default `Debug` configuration and enable the presets for all the other ones.

![image](https://github.com/user-attachments/assets/6e3047c1-f0a8-4250-8842-f48bfa897a47)

## Toolchain for Windows

(To see toolchain setup for building on WSL, check Building For Linux)

Our project support clang using the MSVC toolchain on CLion. On windows, you need to have clang and llvm installed and setup up on you PATH. To do this easily, you can use a package manager like [Chocolatey](https://chocolatey.org/install) and run `choco install llvm` on an admin terminal. After that, you should check if you have clang accessible from terminal by checking `clang -v`.

On CLion side, you should already be able to compile the project, but for better debugging experience you will need to setup the proper toolchain and debugger:

![image](https://github.com/user-attachments/assets/2ac774b1-e7f0-42ec-9b5c-1941ef2147b4)

A couple things to note: make sure that ninja is the build tool, the C and C++ compiler are both clang and clang++ respectfully and the debugger is set to LLDB (the clang native debugger).

That should be it for you to be able to compile the project in acceptable speeds!

## Run configurations

If they are not configured yet, you need to also set a run configuration so that CLion knows how to run your code and which executable to run (note these are different from CMake profiles)

![image](https://github.com/user-attachments/assets/ef0bc342-9f18-492e-9e60-38edf6375a7f)

For running the game itself, create a configuration that runs the Game executable, uses the Game target and uses a working directory of $ContentRoot$ (a macro that specifies the top level directory of the repository). For Unit Tests it is similar, but you want to create a Google Test launch configuration:

![image](https://github.com/user-attachments/assets/84243a1a-870c-4193-b1dd-fdc95bdbcae9)

Under the launch configurations, make sure that you have the run configurations that you just defined.

![image](https://github.com/user-attachments/assets/659e3455-c653-426e-92b5-0cd05182de25)

After that, you should be able to configure, build and run the project.

## Quick Tips

If you are working on code, enable just the Cmake Presets you need instead of always regenerating all the configurations (this can be done under CMakeProfiles >> Edit CMake Profiles Settings...).

Pin your launch configurations to not lose them along all the other automatically generated ones by CLion
