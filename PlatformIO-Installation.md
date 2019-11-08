In order to be able to flash a Platform.io project, you will need to install `PlatformIO-Core`. `PlatformIO-Core` is a lightweight command line tool to work with Platform.io projects. It is the only way to flash Marlin on more modern 32bit boards.

## Installation

Installing `PlatformIO-Core` is relatively easy. You can install it in one command.

```bash
pip install PlatformIO
```

You will probably need to run this as an administrator. On Linux add `sudo` at the beginning of the command and on Windows, run you terminal as administrator (Right click > Run as Administrator).

If you don't have pip installed on Linux :
```bash
sudo apt update
sudo apt install python-pip
```

If Windows doesn't find the `pip` command :

```shell
python -m pip install platformio
```

Once it is installed, you will need to know where it got installed. To do this you can do :

```bash
where platformio
```

And if you are on Windows PowerShell:

```shell
where.exe platformio
```

Just remember where it is installed, you will need that later when configuring the plugin.

### Warning

Do not install this in the same `virtualenv` as OctoPrint. PlatformIO has some dependency conflicts with OctoPrint. If you don't know what this means, it will not happen if you don't try to do it, so don't worry.
