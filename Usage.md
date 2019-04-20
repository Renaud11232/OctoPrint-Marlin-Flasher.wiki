Once everything is installed and properly configured, you should be ready to use the plugin. To do that, go on the main UI page. There you should find a new tab named `Marlin Flasher`.

![Tab](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/plugin_tab.png)

This tab is splitted in four sections. These represents the steps you will have to go through in order to get your firmware flashed on your printer.

## Sketch

![Sketch](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/sketch.png)

In this section you can upload the firmware you will be flashing. You have two options here:
* You can directly use a precompiled `.hex` file.
* You can upload the source code of an Arduino sketch. If you choose to do this, you must send it within a `.zip` file.

## Cores

![Cores](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/cores.png)

This section allows you to install what are called `cores` in `arduino-cli`. Cores contain the board definitions and tools needed in order to compile and upload sketches to specific boards. This is similar to the `Board Manager` in `Arduino IDE`.

**BUT**, in opposition to Arduino IDE, even the official arduino cores are not installed. This means that you will at least have to install the `arduino:avr` core. To do so, search for `arduino` and install the `arduino:avr` core.

![Cores Search](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/cores_search.png)

If your board is not supported by the `arduino:avr` core, you can always install other cores the same way.
If there is no core supporting your mainboard available you still have two options : 

* If your third party board definition comes with a custom package index `.json` file (ie: [Sanguino](https://github.com/Lauszus/Sanguino)), you can configure `arduino-cli` to use it following [this](https://github.com/arduino/arduino-cli#adding-3rd-party-cores).

* If not, you can download the corresponding 3rd party hardware files manually and place them in `~/Arduino/hardware` on Linux or `C:\Users\UserName\Documents\Arduino\hardware` on Windows (ie: [anet-board](https://github.com/SkyNet3D/anet-board))

## Libraries

![Libraries](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/libraries.png)

This section allows you to install additional libraries that might be needed in order to compile the uploaded sketch. To use it simply search for the library name and click the install button.

![Libraries search](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/libraries_search.png)

If the library you want to install is not available through this, you can always manually install it by placing it into `~/Arduino/libraries` or `C:\Users\UserName\Documents\Arduino\libraries` on Windows.

## Flash

![Flash](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/flash.png)

Once your cores and libraries are sucessfully installed, all you need to do is to select the appropriate board and board options and click `Flash`.

![Flash Board](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/flash_board.png)

If everything goes well you should get a green message saying the board was successfully flashed.

If for some reason the compilation or flashing process fails, you will see a pop up showing the error messages.