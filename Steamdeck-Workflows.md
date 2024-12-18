This page describes some of the workflows to use with the Steamdeck, such as uploading builds profiling, and taking captures.

## Basic setup

To make use of any of these features some basic steps need to be required first. Most of the information here is based on the actual documentation and I recommend to read that through as well, especially if you get stuck. https://partner.steamgames.com/doc/steamdeck/loadgames?l=romanian

1. Install Steam OS Devkit Client. The link can be found in this page under Notes For Developers: https://partner.steamgames.com/doc/steamdeck/devkits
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

### Linux Executable

For this we require a Linux executable that can run natively on the deck follow [this guide](https://github.com/BredaUniversityGames/Y2024-25-PR-BB/wiki/Building-for-Linux) first, if you haven't already.

First, make sure you have followed the basic setup section and are able to connect to the SteamOS Devkit Client, this also means having your hotspot on.

In the SteamOS Devkit Client head over to the Title Upload option in the menu bar.

Use the following sections:

![image](https://github.com/user-attachments/assets/610943ff-5809-46e3-b6a0-120cee21780b)

The `linux-dev-rel` folder is automatically generated using the `package_dev_rel_linux.bat` script inside the `scripts/build-system` folder. Before you run the script, make sure you have the release configuration built. You can also use the release with debug information configuration, by building that configuration and packaging it using the `package_dev_rel_deb_linux.bat` script, in that case make sure to change the `Local Folder` option above to point to the `package/linux-dev-rel-deb` folder.

When everything matches the image above, and the packaging process succeeded, you can hit "Upload".

## GPU profiling

Make sure to have enabled the graphics profiling setting in the developer menu, mentioned in the Basic Setup section.

To be able to profile on the Steamdeck you need to have Radeon GPU Profiler (RGP) installed. This is one of AMD's tools to help profile GPU side of applications. This is the NSight Graphics equivelant. 
You can download the application here: https://gpuopen.com/rgp/

Extract the files in C:/ProgramFiles for example and rename the folder to something nicer. (I choose RadeonTools.)

Then back in the SteamOS Devkit Client, under the Launch RGP Capture, make sure to enable it, and add the path of the RadeonGPUProfiler.exe in the second text field.
![image](https://github.com/user-attachments/assets/916712a0-a619-4483-b7cf-4040455526ff)

Hitting RGP Capture, should at this point work correctly and open the RGP profiler with results.


## Renderdoc capture

We can also use RenderDoc on the deck should we need the information. 

This can be achieved through the SteamOS Devkit Client. In the devkit menu there is an option to enable captures: "RenderDoc captures enabled" make sure this is checked. And that the path points to a valid installation of RenderDoc.

First make sure to have RenderDoc version 1.34 installed. This means uninstalling the current version and installing it from here, https://renderdoc.org/builds.

When opening RenderDoc head over to the menu item Tools and from there select Remote Host Manager. In here you can add the IPv4 address you also use for the SteamOS Devkit Client.

If you now launch the application on the deck and hit the "Refresh selected" button in RenderDoc, it should show an application that you can select and then hit "Connect to app".

Now in RenderDoc you can hit the "Capture Frame(s) Immediately" to make a capture. However to be able to inspect it, it first has to be copied over to your machine. Do this by right-clicking on the capture and hitting "save", you can now select a directory to save it to. Now it will start copying over the data over the network, this might take a while.