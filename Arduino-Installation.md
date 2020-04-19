In order to be able to flash an Arduino firmware you will need to install `arduino-cli`. `arduino-cli` is a lightweight command line tool to work with Arduino sketches.

## Download

`arduino-cli` can be download from the official [GitHub page](https://github.com/arduino/arduino-cli/releases). Currently, only version `0.5.0`, `0.6.0`, `0.7.x`, `0.8.x`, `0.9.x` and `0.10.x` are supported by the plugin. There are a few links depending of the environment you will be running it on (Windows, Linux, ...). Pick the one that will work for you. If you are using a Rasberry Pi, you should use the `Linux_ARMv6` version. Download it and extract it somewhere on the system that runs OctoPrint. On Linux, I like to place it in the `/opt` directory. Just remember where you did place it.

## Install script

`arduino-cli` comes with an install script. While it may work well, I would go against using it as it will install the latest version available, which may not be supported by the plugin at the time.
