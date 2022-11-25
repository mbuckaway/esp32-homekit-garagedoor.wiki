# How this Works

## Network Setup

Because this is based on the open source version the Espressif SDK, it is not possible to automatically transfer the WIFI creds over the HAP connection (thru the Home app). To do so requires buying the Apple Homekit license, etc.. However, this module uses my Network component. The network component includes support for Espressif BluFi protocol for provisioning. This allows you to assign the WIFI password through the BluFi app rather than hard coding the password into flash memory. The network component still allow you to hard code the WIFI, if you want, but I no longer recommend it. Using the BluFi app, you can enter "custom data" which are interpreted as custom commands. This allows you to reset the WIFI password settings, reset the HAP settings, or reboot the device without touching it.

For more information on BluFi, see [BluFi Docs](https://docs.espressif.com/projects/esp-idf/en/v4.4.3/esp32/api-guides/blufi.html?highlight=blufi) and [BluFi API](https://docs.espressif.com/projects/esp-idf/en/v4.4.3/esp32/api-reference/bluetooth/esp_blufi.html?highlight=blufi)

Search the Apple App Store for Espressif EspBluFi app.

## IO Pins

The garage door software uses three GPIO pins on the ESP32:

- GPIO 26 for the relay
- GPIO 25 for the close sensor
- GPIO 27 for the open sensor

The relay should be a buffered relay board. You can find them on Aliexpress or elsewhere.

## Door Sensors

The difference with this controller is it uses both a switch on the lower part of the door to sensor it's actually closed and a switch on the upper side of the door to sensor it's actually open. With only a close switch, one can only assume the garage door actually makes it all the way up to be open. The two switches allow us to add a motion sensor service to sensor when the door is in motion. I use that to turn the garage light automatically on when the door moves.

## Homekit Accessories

The code configures the following services that make up the garage door accessory:

- Garage Door
- Close Sensor
- Open Sensor
- Motion Sensor (sense when the door is in motion)
- Switch to force the door to move (used for automations to override security "issues")
- Switch to close the door when it is open (and only open). Homekit sometimes loses the door status and this control is required for automation to work reliably.

What is missing from this unit is the obstruction detection. At some point, I may add a eye beam to detect something is in the way, but the old garage door already has that as a safety features, so having your phone notify you of the obstruction seems moot.

The code uses a button library to monitor the door switches and automatically debounces the switches. Additionally, the routine the monitors the open and close switches updates Homekit with the changes in status, so the home app almost instantly. However, Homekit seems to have a bug in it where if you control the door without using the Home App, it loses track of the door status. The code updates the status correctly, but Homekit seems to ignore it. That said, it does correct itself when the door is fully closed.

## Status LEDS

For my device, I included two LED's connected to the switches through resistors. There is no GPIO for these and they are completely optional. I had issues with the door switches not working. During the winter, ice built up on the bottom of the door, and the close switch needed to be repositioned. Include them if you want, but they are not required.

## BluFi Docs

For more information on BluFi, see [BluFi Docs](https://docs.espressif.com/projects/esp-idf/en/v4.4.3/esp32/api-guides/blufi.html?highlight=blufi) and [BluFi API](https://docs.espressif.com/projects/esp-idf/en/v4.4.3/esp32/api-reference/bluetooth/esp_blufi.html?highlight=blufi)
