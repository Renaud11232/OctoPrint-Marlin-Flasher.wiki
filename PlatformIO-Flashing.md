Once everything is installed and properly configured, you should be ready to use the plugin. To do that, go on the main UI page. There should be a new tab named **Marlin Flasher**. The content of this tab depends on the configured platform. Using Platform.io, this tab is split in two sections for the different steps you will have to go through in order to get your firmware flashed on your printer.

## Platform.io Project

![Project Section](img/usage/platformio/project.png)

In this section you can upload a `.zip` file containing the source code of a Platform.io project. This file should contain the `platformio.ini` file correctly configured.

## Flash

![Flash Section](img/usage/platformio/flash.png)

This section starts the compilation and flashing process. Depending on the power of the computer hosting OctoPrint, this may take some time.

If everything goes well you should be granted with a green message saying the flashing process ended successfully.

If for some reason the compilation or flashing had to fail, you will get a pop up showing the available errors.
