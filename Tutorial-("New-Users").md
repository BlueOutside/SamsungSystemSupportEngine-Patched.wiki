# Welcome to this tutorial for "new users" ! 
> You need to follow this tutorial if you haven't ever tried to install Samsung System Support Engine (AKA run Samsung Settings) on your device !

> [!IMPORTANT]
> The patch only applies to x86/64 PCs ! ARM PCs aren't supported for the time being.

You will need:
- A version of this driver that has a patched version of the engine on the repo (Each patched engine has it's own branch. The driver is a .CAB file which you can open in explorer) : https://www.catalog.update.microsoft.com/Search.aspx?q=Samsung%20System%20Support%20Service%20
- The patched SamsungSystemSupportEngine executable from the repo.
- A *Samsung* phone.
- That's it !

Let's get started !

1. Make a directory in your C drive named `SamSysSupSvc`.
2. Open the cab of the driver you downloaded from  the Microsoft update catalog then copy the 2 drivers and the content of the settings_x64 cab to the SamSysSupSvc folder you created.
> [!NOTE]
> The cab file of the driver should have a REALLY long name like `34b1735e-465c-41e0-a5c0-a3d1da670fca_867a87a648efc52cad548ada68be3d4c6d2a0be7.cab` for example. The photo right under is the content of that cab by the way.

![TutorialImage](https://github.com/BlueOutside/SamsungSystemSupportEngine-Patched/blob/7.0.10.0/Images/Tutorial_Images/FileCopy.png?raw=true)\
3. Open device manager and expand the other devices dropdown.
4. Select a device (boxed text) and update it. Select `Browse my computer for drivers` --> `Let me select from a pilot list available on my computer` --> `Show all devices` --> `Have Disc`.\
![Devices](https://github.com/BlueOutside/SamsungSystemSupportEngine-Patched/blob/6.3.3.0/Images/Tutorial_Images/Devices.png?raw=true)
 > Select the drivers you copied to `SamSysSupSvc`. Once installed, Samsung Settings and Samsung Continuity Service should automatically install. Once that's done you can uninstall the driver.
5. Copy the patched engine you downloaded from the repo to the `SamSysSupSvc` folder you made.
6. Launch a command prompt as **administrator** and type in this command : `sc create "SamsungSystemSupportEngine Service" binPath=C:\SamSysSupSvc\SamsungSystemSupportService.exe start=auto`.
7. Reboot and **enjoy** !


