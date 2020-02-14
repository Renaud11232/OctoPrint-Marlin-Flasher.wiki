Once everything is installed and properly configured, you should be ready to use the plugin. To do that, go on the main UI page. There should be a new tab named **Marlin Flasher**. The content of this tab depends on the configured platform. Using Platform.io, this tab is split in two sections for the different steps you will have to go through in order to get your firmware flashed on your printer.

## Platform.io Project

![Project Section](img/usage/platformio/project.png)

In this section you can upload a `.zip` file containing the source code of a Platform.io project. This file should contain the `platformio.ini` file correctly configured.

## Flash

![Flash Section](img/usage/platformio/flash.png)

This section starts the compilation and flashing process. Depending on the power of the computer hosting OctoPrint, this may take some time.

If everything goes well you should be granted with a green message saying the flashing process ended successfully. Some board will still need a manual reset before they use the new firmware.

If for some reason the compilation or flashing had to fail, you will get a pop up showing the available errors.

### Caution

Some boards need to use the `mbed` upload protocol, ie: BigTreeTech SKR 1.3. Which basically means your board appears as a removable drive. If this is your case make sure you've read [PlatformIO Installation](PlatformIO-Installation).

Once you have everything setup you **need** to *eject* the SD card from Marlin/OctoPrint so PlatformIO can access it.

You can do this directly in OctoPrint using the *Release SD card* button or on your printer screen.

![Release SD Card](img/usage/platformio/eject.png)
