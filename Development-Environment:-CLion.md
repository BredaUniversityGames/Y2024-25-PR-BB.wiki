## Install CLion

Install CLion from their website: [Link](https://www.jetbrains.com/clion/)

You will also have to signup and activate your student license unless you feel like paying.

After cloning the repository, you should open the root folder inside CLion.
You should see a menu popup for configuring CMake. Remove the default `Debug` configuration and enable the presets for all the other ones.

![image](https://github.com/user-attachments/assets/6e3047c1-f0a8-4250-8842-f48bfa897a47)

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
