Follow this to find out what you need to do to build your own custom LED matrix and get it working quickly. The size or the number of LEDS/m of LED strips can be modified to fit your needs.

# **Materials**

Links to the devices I used are provided.

**Necessary**:
* [Arduino](https://store.arduino.cc/usa/arduino-uno-rev3)
* [WS2812B LED Strip](https://www.amazon.com/CHINLY-Individually-Addressable-Waterproof-waterproof/dp/B01LSF4Q00/ref=sr_1_5?ie=UTF8&qid=1550172288&sr=8-5&keywords=ws2812b&th=1) - or similar variants
* 200 to 500 ohm Resistor
* 100 to 1000 uF Capacitor rated for >5V
* Jumper Wires
* Breadboard
* Something to mount your LED strips on

**Optional**:
* 5V Power Supply - depending on number of LEDS and required brightness
* USB-B Cable  - if you want to power the Arduino using the power supply
* Soldering Iron

**Step 1**. Decide whether or not to cut your LED strip(s). If you cut and solder your strips together with jumper wires it will look uniform and all LEDs will face the same direction. I would do this for permanent application. I will not be cutting my LED strip for the purpose of this demo, as such I must bend the strip at the end of each row (creating a serpentine pattern) which leaves 1 LED at the beginning and end of each row facing sideways instead of forward.

**Step 2**. Determine how to mount your LED strip(s). I would suggest using Pegboard and Zipties to make it look nice. Or you can use cardboard and packing tape, like me.

![Image of LED Layout](https://github.com/malloysm/387_midterm/blob/master/LED_show_matrix.png?raw=true)

**Step 3**. Set up your LED strip matrix with dimensions of your choosing, **run the strips horizontally - starting at the upper left hand corner**. I made my matrix 15 (columns) by 10 (rows) = 150 LEDs total. Make sure all rows are the same length for simplicity (the first and last rows can be exceptions, though this will require applying a shift in the code). To avoid having the factory soldered joint at the bend at the edges, my first row is only 14 LEDs. Thus I will apply a shift in the code for it to work properly (this will be discussed later).

![Image of need for LED Shift](https://github.com/malloysm/387_midterm/blob/master/LED_shift.png?raw=true)

**Step 4**. Wire it up. Connect the Data Wire (green) to the resistor through the breadboard, then connect the resistor to a Digital Pin on the Arduino (I used Pin 3). Connect the Arduino's GND Pin to the (-) rail on the breadboard, and connect the capacitor across the (+) and (-) rails (short lead of the capacitor goes to the (-) rail). Next, the length of your LED strip and the number of LEDs/m determines where to attach PWR and GND to the LED strip - the manufacturer should have these details available. My LED strip requires power connection at both ends because it has 30 LEDs/m and is more than 3m. Thus, at both ends of my LED strip, I connected the red PWR wire to the (+) rail and the white GND wire to the (-) rail on the breadboard. Then, depending on your power supply follow the steps below. Follow step a). if you are using the Arduino as the power supply, or follow step b). if you are using a separate power supply.

_4a.)_ Power through Arduino. Connect the 5V Pin to the (+) rail on the breadboard. This method can only handle about 400mA, and each color LED requires about 20mA at full brightness (60mA for 1 LED at full white). Read these to learn more about the LEDs and Power: [FastLED Brightness Scale](https://github.com/FastLED/FastLED/wiki/FastLED-Temporal-Dithering), and [FastLED Power Notes](https://github.com/FastLED/FastLED/wiki/Power-notes). I am using this method because I have set the Brightness to 32 (1/8 full power) and am not powering all the LEDs at once. Although 150x20mA/8=375mA, so each LED in the strip can be powered if only pure R (255,0,0), G (0,255,0), and B (0,0,255) are used. I find the Brightness and 1/8th power to still be plenty.

![Image of Board Layout for 4a.)](https://github.com/malloysm/387_midterm/blob/master/BoardLayout_Complete.jpg?raw=true)

_4b.)_ Power through a separate supply. The manufacturer of my LED strip suggests a 5V, 10A supply. 150x60mA=9A, so that suggestion makes sense. Connect PWR and GND from the supply to the (+) and (-) rails on the breadboard respectively. If you want to power the Arduino off this supply also, I suggest using a USB-B cable - stripping one end and connecting the PWR and GND wires to (+) and (-) respectively. I do not suggest powering through the 5V Pin on the Arduino as it bypasses all of its built in protections.

**Step 5**. Download the [FastLED.h](https://github.com/FastLED/FastLED/releases) library. Unzip the folder and place it in your Arduino installation's libraries folder: `\Arduino\libraries`.

**Step 6**. Download my demo code and open it in the Arduino application. You can run it as is on your LED matrix (even if your dimensions are different - it just might be cutoff or slightly distorted). Once you start editing the code to match your matrix dimensions, my pixel art will no longer work.

Click the image to watch the demo in action:
[![Watch the video](https://img.youtube.com/vi/Hkixe17eoJc/maxresdefault.jpg)](https://youtu.be/Hkixe17eoJc)

**Step 7**. Edit the code to match your matrix dimensions (`Lines 12,13,81,106,138`), number of LEDS (`Line 7`), brightness level (`Line 8`), and the layout of your matrix (serpentine or conventional) (`Line 16`). Read the comments in the code, they are very helpful for understanding what is happening.

**Step 8**. Edit the shift. In `Line 72` I have applied a shift of one to the left to offset the shift right I made in the setup of my matrix I mentioned earlier. If your first LED on the first row is in the correct position comment out this line of code. Or change the value to match how offset your first LED is to the rest of the matrix.

**Step 9**. Make all your changes to create pixel art in the `void loop()` function. My functions you can use are described in the tab to the right, and are also described/demonstrated in the code. Use a color picker to define RGB colors by pasting `uint8_t 'Single Letter Variable'[3] = {R,G,B};` at the top of the loop function and editing the RGB values and variable name. This allows you to use that variable in a pointer matrix. Create a matrix as shown in the image below that matches the number of columns and rows you defined. Each row needs to be started with `{` and ended with `},` and each "LED" or "pixel" inside needs separated with a `,`. The number of spaces between values does not matter. I also suggest adding comments to keep track of the columns and rows, as used in the demo code. Make sure to start the count at 0.

![Image of Code](https://github.com/malloysm/387_midterm/blob/master/Mcode.jpg?raw=true)


Code with the corresponding pixel art overlayed:

![Image of Code with Overlay](https://github.com/malloysm/387_midterm/blob/master/Mcoloredcode.jpg?raw=true)


**Step 10**. Upload your code to the Arduino and watch your pixel art come to life!



