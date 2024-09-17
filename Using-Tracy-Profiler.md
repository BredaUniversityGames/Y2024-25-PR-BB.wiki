For real time profiling we use Tracy Profiler.

# Getting and using the profiler

1. You will need to have the Tracy Server, as it uses a separate application which can connect any client instances of Tracy, our project being one of them.
> - the profiler [windows-0.11.1.zip](https://github.com/wolfpld/tracy/releases/download/v0.11.1/windows-0.11.1.zip)
> - the documentation (there is some really cool stuff in here) [tracy.pdf](https://github.com/wolfpld/tracy/releases/download/v0.11.1/tracy.pdf)
2. Extract the zip and run tracy-profiler.exe
3. Run our application
4. Connect to the client that appears in Tracy

Tracy is integrated in our project, so we can also use it to profile the Steamdeck. 
1. Make sure that Tracy is enabled in your build.
2. Follow the tutorial to build for WSL, and then how to upload to Steamdeck.
3. Being connected to the Steamdeck, means that you have a hotspot open and the Steamdeck is connected.
4. Run the application on Steamdeck and a client should appear on Tracy.
5. Connect to the client and have fun profiling.

# Integrating Tracy into your code

Tracy requires commands to be sent from the application to the tracy client, which sends them out to be picked up by the server.
These commands are sent using Macros in your code. 

To add a whole function to be profiled place ``ZoneScoped;`` as the first line in the function.


    void PerformanceTracker::Render()
    {
        ZoneScoped;
        ...
    }

A function with multiple zones will need to declare a zone variable as the parent of the child zones it will contain.

Declare the variable with 

    void Engine::Run()
    {
     ZoneNamed(zone, "Engine Run"); // zone is the ScopedZone variable

        {
            ZoneNamedN(zone, "ImGui Render", true); // use zone as parent zone
            ImGui::Render();
        }

    }

For more information refer to the official documentation -> [tracy.pdf](https://github.com/wolfpld/tracy/releases/download/v0.11.1/tracy.pdf)



