# Circuit

I never created a schematic for the device because it literally is nothing more than a ESP32, a relay, and two switches. However, for those who are not so electronics inclined, I've add a description below:

I used a ESP32 DevKitC v4 from Aliexpress, but you can buy them anywhere. DigiKey has them if you want it tomorrow. There is one switch mounted at the top of the garage door (door open sensor) and one switch near the bottom of the door (door closed sensor). They are wired directly to the associated GPIO on the ESP32 devkit board. No capacitors or resistors are required because switch debounce is done in software. The switches are active low, so the other side of the switches go to ground on the ESP32. I used a reed switch for the top of the door and a magnetic door close switch for the bottom of the door which I found locally at a hobby electronics shop.

The relay board takes another GPIO - mine is a 5v relay board, so I wired the 5v line to the 5v line on the ESP32, and ground to the ESP32 ground, and the data line to the ESP32 GPIO. Lots of these are on Alliexpress, but my favourite supply shop locally had them. The other side of the relay board uses the N/O connections to connect to the garage door switch - so it takes the place of a human. The relay is toggled for about 400ms. I suggest wiring everything on a breadboard first, and get it working. I used a set of dip switches to similar the door switches for testing.

I power the device from the USB port from a cheap USB power supply which is plugged into the wall in my garage.

If you want to connect the LED's as I have, connect one side if the LED to 5V through a 100ohm resistor, and the other side to the door switch (or to your protoboard). When the switch closes, it will activate the LED and the GPIO.
