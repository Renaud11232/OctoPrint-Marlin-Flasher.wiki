In addition to the Settings Menu, you can also configure the plugin directly by modifying the configuration file. The configuration has the following structure :

```yaml
plugins:
  marlin_flasher:
    arduino:
      sketch_ino: Marlin.ino
      cli_path: /path/to/arduino-cli
      additional_urls: 'https://what.ever/boards.json'
    platformio:
      cli_path: /path/to/platformio
    max_upload_size: 20
    platform_type: arduino
```
