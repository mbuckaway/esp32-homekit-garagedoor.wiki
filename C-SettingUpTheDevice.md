# Setting Up the Device

## The Easy Way: Flashing a Release

If you use the same set of defaults as described above (pin assignments, BluFi support, etc.), you can download a release package and flash the code without having to build it yourself. The flash.sh script is included with the release package.

This does require the ESP-IDF sdk to be installed as it uses the IDF esptool.py flash the code.

Releases can be found [HERE](https://github.com/mbuckaway/esp32-homekit-garagedoor/releases)

## Building the Code

This project is based on the ESP-IDF.

Make sure to run the updatemodules.sh script if you did not get the code recursively. It has a dependancy on the Espressif HomeKit SDK, my own Network module, and my modified button module orginally from craftmetrics/esp32-button.

First, configure idf with menuconfig:

```bash
idf.py menuconfig

Make sure to set the GPIO pins to what you intend to use. Also, use the hard coded Homekit code, but make sure there are no duplicates on your network. Make sure BluFi is enabled under WIFI Configuation. Hard coding the WIFI credentials is NOT recommended.

The reconnect timeout of 8 secs is sufficient. The reboot count of 100 is also good. This will cause the ESP32 to reboot when it hits 100 WIFI connect retries. For the button configuration, there is a 2 second delay on the RESET button. Change this to 5 seconds or whatever. When the devices reset button is held for x secords, the homekit setup is wiped, and the device restarted. This is required to move the device to another homekit installation or to reset the device from scratch.

Flash and run the monitor:

```bash
idf.py flash
idf.py monitor
```

## Setting up the Device

The easiest way to setup Homekit is to use the USB cable and the ESP-IDF monitor. This allows you to see the QR code generated in the log. Unlike production Homekit devices, there is no way to autoprivision the WIFI password through homekit. While it is possible, it requires a Homekit license from Apple and the MFi from Espressif. For home use, use the BluFi app to set the WIFI credentials.

add text here about using the BluFi app

With the IDF monitor running, you will get a screen full of data and a QR code. The first QR code is for homekit. If you mess up anything, hold the boot button down for 10 seconds to wipe the configuration or use a custom command hapreset for BluFi, and start over. Open the Homekit app on your iPhone, and add an accessory. Scan the first QR code with Home app, and it should find the GarageDoor accessory. At this point, it's fairly quick to add the accessory. Because of all the different sensors in this device, it's a good idea to use "separate tiles" to display them. Open the setting for the garage door item in the Home app, and select the separate files item.

That is it. You can now use the Home app or Siri to control the device. The default names are ESP "item name". You can change them on your Home app.
