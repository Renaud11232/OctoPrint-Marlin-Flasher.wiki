In order to use the plugin properly you will have to install two separate things:
1. The `arduino-cli` tool
2. The plugin itself

## Arduino-cli
First, download `arduino-cli` from the official [Github page](https://github.com/arduino/arduino-cli). There are a few links depending on what environment you will be using it (Windows/Linux/...).
Once downloaded, extract the archive, place the extracted program where you want it to be, and maybe rename it to `arduino-cli` (or `arduino-cli.exe` on Windows). On linux, I like to place such softwares in the `/opt` directory. So, after renaming and moving the executable, I now have a `/opt/arduino-cli` executable file.

### New method

There's also an install script now. I didn't use it, but the result should be the exact same.

## Plugin
We now need to install the plugin itself. The easiest way of doing so is to install it through the plugin manager. Once installed and enabled, Octoprint will tell you that it needs to be restarted in order to properly enable the plugin, do it.