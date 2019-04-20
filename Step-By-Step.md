## Installation

In order to use the plugin properly you will have to install two separate things:
1. The `arduino-cli` tool
2. The plugin itself

### Arduino-cli
First, download `arduino-cli` from the official [Github page](https://github.com/arduino/arduino-cli). There are a few links depending on what environment you will be using it (Windows/Linux/...).
Once downloaded, extract the archive, place the extracted program where you want it to be, and maybe rename it to `arduino-cli` (or `arduino-cli.exe` on Windows). On linux, I like to place such softwares in the `/opt` directory. So, after renaming and moving the executable, I now have a `/opt/arduino-cli` executable file.

### Plugin
We now need to install the plugin itself. The easiest way of doing so is to install it through the plugin manager. Once installed and enabled, Octoprint will tell you that it needs to be restarted in order to properly enable the plugin, do it.

## Configuration

Once Octoprint is running again, reload the Octoprint page. You will now be prompted with a setup wizard asking you a few things.

![Setup Wizard](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/setup_wizard.png)

The only thing that you **need** to change is the `Path to arduino-cli`. Here you need to set the full path to the executable we installed earlier. On Linux it should look like `/path/to/arduino-cli` and on Windows, `C:\path\to\arduino-cli.exe`. If you followed what I did earlier and placed the executable in `/opt` you should type in `/opt/arduino-cli`.

The other two options *probably* don't need to be changed. The `Sketch .ino` option lets you set the name of the sketch file that will be compiled later on. If you are planning to flash Marlin on your printer, `Marlin.ino` will work. FInally the `Maximum sketch size` defines the file size limit that you will be able to upload. Once again, for Marlin, `20`MB should work.

You can now click `Finish`.

These settings can also be edited later. To do that simply click on the little wrench at the top of the page to access Octoprint's settings, look for the `Marlin Flasher` settings and here you can edit them again.

![Settings](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/settings.png)

## Use

