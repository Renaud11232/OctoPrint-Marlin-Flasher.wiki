Once Octoprint is running again, reload the Octoprint page. You will now be prompted with a setup wizard asking you a few things.

![Setup Wizard](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/setup_wizard.png)
The only thing that you **need** to change is the `Path to arduino-cli`. Here you need to set the full path to the executable we installed earlier. On Linux it should look like `/path/to/arduino-cli` and on Windows, `C:\path\to\arduino-cli.exe`. If you followed what I did earlier and placed the executable in `/opt` you should type in `/opt/arduino-cli`.

The other two options *probably* don't need to be changed. The `Sketch .ino` option lets you set the name of the sketch file that will be compiled later on. If you are planning to flash Marlin on your printer, `Marlin.ino` will work. FInally the `Maximum sketch size` defines the file size limit that you will be able to upload. Once again, for Marlin, `20`MB should work.

You can now click `Finish`.

These settings can also be edited later. To do that simply click on the little wrench at the top of the page to access Octoprint's settings, look for the `Marlin Flasher` settings and here you can edit them again.

![Settings](https://raw.githubusercontent.com/Renaud11232/OctoPrint-Marlin-Flasher/master/extras/wiki/img/settings.png)

You may also want to add custom boards. This is now possible directly through the configuration pages. Just add the URL to you custom boards definition, click save, and search for your new core/s.
