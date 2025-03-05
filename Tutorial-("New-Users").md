# Welcome to this tutorial for "new users" ! 
> You need to follow this tutorial if you haven't ever tried to install Samsung System Support Engine (AKA run Samsung Settings) on your device !

> [!IMPORTANT]
> The patch only applies to x86/64 PCs ! ARM PCs aren't supported for the time being.

You will need:
- Version 6.3.3.0 of this driver : https://www.catalog.update.microsoft.com/Search.aspx?q=Samsung%20System%20Support%20Service%20
- The patched SamsungSystemSupportEngine executable from the repo.
- A *Samsung* phone.
- That's it !

Let's get started !

1. Make a directory in your C drive named `SamSysSupSvc`.
2. Open the cab of the driver then copy the 2 drivers and the content of the settings_x64 cab to the SamSysSupSvc folder you created.\
![TutorialImage](https://github.com/BlueOutside/SamsungSystemSupportEngine-Patched/blob/6.3.3.0/Images/Tutorial_Images/FileCopy.png?raw=true)
3. Open device manager and expand the other devices dropdown.
4. Select a device (boxed text) and update it. Select `Browse my computer for drivers` --> `Let me select from a pilot list available on my computer` --> `Show all devices` --> `Have Disc`.\
![Devices](https://github.com/BlueOutside/SamsungSystemSupportEngine-Patched/blob/6.3.3.0/Images/Tutorial_Images/Devices.png?raw=true)
 > Select the drivers you copied to `SamSysSupSvc`. Once installed, Samsung Settings and Samsung Continuity Service should automatically install. Once that's done you can uninstall the driver.
5. Copy the patched engine you downloaded from the repo to the `SamSysSupSvc` folder you made.
6. Launch a command prompt as **administrator** and type in this command : `sc create SamsungSystemSupportEngine Service binPath=C:\SamSysSupSvc\SamsungSystemSupportService.exe start=auto`.
7. Reboot and **enjoy** !


