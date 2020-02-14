In order to be able to flash a Platform.io project, you will need to install `PlatformIO-Core`. `PlatformIO-Core` is a lightweight command line tool to work with Platform.io projects. It is the only way to flash Marlin on more modern 32bits boards.

## Installation

Installing `PlatformIO-Core` is relatively easy. You can install it in one command.

```bash
pip install platformio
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

Once it is installed, you will need to know where it got installed. To do this you can do (Linux and Windows' cmd) :

```bash
where platformio
```

And if you are on Windows PowerShell:

```shell
where.exe platformio
```

Just remember where it is installed, you will need that later when configuring the plugin.

### Warning

Do not install this in the same `virtualenv` as OctoPrint. PlatformIO has some dependency conflicts with OctoPrint.

## udev rules and groups (Linux only)

On Linux, you will need to add some custom udev rules for PlatformIO and permissions for your user.

```bash
curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core/master/scripts/99-platformio-udev.rules | sudo tee /etc/udev/rules.d/99-platformio-udev.rules
sudo systemctl restart udev
sudo usermod -a -G dialout $USER
sudo usermod -a -G plugdev $USER
```

Once it's done you may have to restart the machine.

## ARMmbed boards (Linux only)

Some boards need to use the `mbed` upload protocol, ie: BigTreeTech SKR 1.3. Which basically means your board appears as a removable drive.

On Windows hosts this will work perfectly fine out of the box as the board will be automatically mounted and assigned a partition letter.

On Linux (including Raspberry Pi's), things can be a little bit more complex, as the removable disks are not mounted automatically without some configuration.

The way I found to be the easiest to set up is to install and enable `udevil` and allow the user to mount/unmount pluggable devices.

```bash
sudo adduser pi plugdev
sudo apt update
sudo apt install udevil
sudo systemctl enable devmon@pi
sudo systemctl start devmon@pi
```
On a Raspberry Pi running OctoPi, you can use these commands as they are. Otherwise, be sure to type in the name of the user that runs OctoPrint instead of `pi`

### Unit file devmon@pi.service does not exist.

Due to a bug in  the package `udevil@0.4.4-1`, the service file is not created at the right place. To fix this, you can do :

```bash
sudo cp /usr/lib/arm-linux-gnueabihf/systemd/system/devmon\@.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable devmon@pi
sudo systemctl start devmon@pi
```
