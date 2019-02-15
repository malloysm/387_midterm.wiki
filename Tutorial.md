Follow this to find out what you need to do to build your own custom LED matrix and get it working quickly. The number or size or the number of LEDS/m of LED strips can be modified to fit your needs.

Materials

Links to the devices I used are provided.

Necessary:
* [Arduino](https://store.arduino.cc/usa/arduino-uno-rev3)
* [WS2812B LED Strip](https://www.amazon.com/CHINLY-Individually-Addressable-Waterproof-waterproof/dp/B01LSF4Q00/ref=sr_1_5?ie=UTF8&qid=1550172288&sr=8-5&keywords=ws2812b&th=1) - or similar variants
* 300 to 500 ohm Resistor
* >100uF Capacitor rated for >5V
* Jumper Wires
* Something to mount your LED strips on

Optional:
* 5V Power Supply - depending on number of LEDS and required brightness
* Power Cord - if using power supply
* USB Cable  - if you want to power the Arduino using the power supply
* Soldering Iron

Step 1. Decide whether or not to cut your LED strip(s). If you cut and solder your strips together with jumper wires it will look uniform and all LEDs will face the same direction. I would do this for permanent application. I will not be cutting my LED strip for the purpose of this demo, as such I must bend the strip at the end of each row (creating a serpentine pattern) which leaves 1 LED at the beginning and end of each row facing sideways instead of forward.

Step 2. Determine how to mount your LED strip(s). I would suggest using Pegboard and Zipties to make it look nice. Or you can use cardboard and packing tape, like me.

Image here, with arrows,words

Step 3. Set up your LED strip matrix with dimensions of your choosing, run the strips horizontally to the ground - starting at the upper left hand corner. I made my matrix 15 (columns) by 10 (rows) = 150 LEDs total. Make sure all rows are the same length for simplicity (the first and last rows can be exceptions, though this will require applying a shift in the code). To avoid having the factory soldered joint at the bend at the edges my first row is only 14 LEDs, thus I will apply a shift in the code for it to work properly.



