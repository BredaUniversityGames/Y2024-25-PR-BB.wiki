This page describes some of the workflows to use with the Steamdeck, such as uploading builds profiling, and taking captures.

## Basic setup

To make use of any of these features some basic steps need to be required first. Most of the information here is based on the actual documentation and I recommend to read that through as well, especially if you get stuck. https://partner.steamgames.com/doc/steamdeck/loadgames?l=romanian

1. Install Steam OS Devkit Client. This can be found in the Steam Store and as such downloaded through steam itself. https://steamcommunity.com/app/943760
2. Then you need to enable developer mode on your Steam Deck. This can be achieved by going to the Settings menu and clicking the System menu. From there you can enable it.
3. Then head to the bottom of all the setting options and enter the Developer menu. From there, enable the following settings:
  a. System tracing
  b. Graphics profiling
  c. CEF remote debugging
  d. Steam input layout dev mode
4. The BUas network doesn't like connecting to different devices over their network, so instead we need to use the mobile hotspot in your laptop. If you open the start menu on your laptop and search for "mobile hotspot" a menu should pop up. (If not ask someone discord.) Then enable the hotspot and make sure the Steamdeck is connected to this network. 
5. Then, still in the Developer menu, we can pair a new host by clicking on the "Pair new host" button. From the SteamOS Devkit Client enter the IPv4 of the device, this can be found in the network options of the Steamdeck or in the hotspot menu. Make sure the port stays at 32000. At this point a successful connection should happen, if not contact Ferri.

## Uploading

First, make sure you have followed the basic setup section and are able to connect to the SteamOS Devkit Client, this also means having your hotspot on.

In the SteamOS Devkit Client head over to the Title Upload option in the menu bar.

### Windows Executable
// TODO: remove this later since we shouldnt do this

Use the following sections:
![image](https://github.com/user-attachments/assets/f7149351-12f8-4760-8ffd-44ab4e51e2b0)
This will use a Windows build, because Steam Play is selected.

Currently the steam_build folder is something that manually has to be set up. You can create the folder yourself and copy over the assets and shaders folders. Finally copy over the executable into this folder.

### Linux Executable

For this we require a Linux executable that can run natively on the deck follow [this guide](https://github.com/BredaUniversityGames/Y2024-25-PR-BB/wiki/Building-for-Linux) first, if you haven't already.

First, make sure you have followed the basic setup section and are able to connect to the SteamOS Devkit Client, this also means having your hotspot on.

In the SteamOS Devkit Client head over to the Title Upload option in the menu bar.

Use the following sections:

![image](https://github.com/user-attachments/assets/68730caa-89b4-4ba6-88bb-766c2819a643)

Currently the steam_build folder is something that manually has to be set up. You can create the folder yourself and copy over the assets and shaders folders. Finally copy over the executable into this folder.


## GPU profiling

Make sure to have enabled the graphics profiling setting in the developer menu, mentioned in the Basic Setup section.

To be able to profile on the Steamdeck you need to have Radeon GPU Profiler (RGP) installed. This is one of AMD's tools to help profile GPU side of applications. This is the NSight Graphics equivelant. 
You can download the application here: https://gpuopen.com/rgp/

Extract the files in C:/ProgramFiles for example and rename the folder to something nicer. (I choose RadeonTools.)

Then back in the SteamOS Devkit Client, under the Launch RGP Capture, make sure to enable it, and add the path of the RadeonGPUProfiler.exe in the second text field.
![image](https://github.com/user-attachments/assets/916712a0-a619-4483-b7cf-4040455526ff)

Hitting RGP Capture, should at this point work correctly and open the RGP profiler with results.


## Renderdoc capture

TODO

notes:
- Renderdoc 1.27 required