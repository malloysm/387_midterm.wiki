### Not a Function: Color Variables

This is not a function, but is important to understanding and getting the code to work. The user should create their own color variables at the beginning of the `void loop()` function. The color variables are an array of 3 RGB values (0-255) ([Google's Color Picker](https://www.google.com/search?q=color+picker)). The variable can be whatever you want, but I suggest keeping it a single letter in order for the visual matrix creation to work properly. Use it like this: `'Variable'[3] = {Red value, Green value, Blue value};`

Example, create 'Y' as a variable for yellow: `uint8_t Y[3] = {255,255,0};`

### XY

I did not make this function, it is from the `XYmatrix.ino` example code that is included in the FastLED library. However, I did modify it slightly.

The function is called like this: `XY(row number, column number)`. This takes the matrix coordinates of an LED (counting from the upper left corner of the matrix) and converts it to corresponding LED number. This is done by first checking if the layout of the matrix is serpentine or not, and then performing a simple calculation. I added some simple code that you can use to shift the output value (in case your first row is not the same length as the rest of your matrix). I also added a check, using modulo, that will not allow a value higher than `NUM_LEDS` to be returned (instead it is wrapped back to 0), which is useful with shifting and prevents overflow.

This function is typically used within the FastLED function `leds[  ]` to assign a color to an LED.
Example - set LED in row 1, column 3 to Red: `leds[XY(1,3)] = CRGB(255,0,0);`


### LightEmUp

This function takes a 'ColorMap' matrix, assigns the colors to the respective LED using the XY function, and then applies the changes once all LEDs are assigned using `LED.show();` This is implemented using for loops to cycle through each coordinate in the matrix. Pointers are used to find the RGB values to be used in color assignment. _Make sure in the function declaration you change the number of columns to match the_ `NumberOfColumns` _defined at the beginning of the code:_ `void LightEmUp(uint8_t *ColorMap[][edit this number here])` (Line 81).

A '**ColorMap**' is my term for a matrix whose values point to the memory location of the user defined colors. This allows the user to visually map their pixel art in matrix form. For example, where `NumberOfRows=3` and `NumberOfColumns=5`, and the user has assigned the variables `R`, `B`, and `G` as arrays of 3 numbers 0-255:

`uint8_t *ColorMap1[NumberOfRows][NumberOfColumns] = {`

`{R, R, B, B, B},`

`{B, B, B, B, B},`

`{G, G, G, G, G},`

`};`

With a ColorMap defined, the function can be easily called: `LightEmUp(ColorMap1);` which finds and assings color values with the code: `CRGB(*(ColorMap[row][column]),*((ColorMap[row][column])+1),*((ColorMap[row][column])+2));`
A value in the ColorMap matrix points to the memory location of the user defined color. The value at this location is accessed to determine the R value. Adding 1 to the location allows the G value to be recovered, and 2 for B.

### Change1LED

This simple function allows the user to change a single LED by inputting the coordinates and their color variable.

Use it like this: `Change1LED(row number, column number, color variable);`

### CustomDrawColor

This functions allows you to use a matrix of integers to define in what order to change the LEDs to a certain color. You can start from 1 and go all the way up to NUM_LEDS. A '0' means do not change the value at that coordinate. Using the same number in multiple locations changes the values of those LEDs at the same time. Skipping a number increases the amount of wait time between LEDs changing. The function works by inputting a matrix of numbers, a color variable, and a delay amount (in milliseconds) between each count - use it like this: `CustomDrawColor(number matrix, color variable, wait time);` _Make sure in the function declaration you change the number of columns to match the_ `NumberOfColumns` _defined at the beginning of the code:_ `void CustomDrawColor(uint8_t Draw[][edit this number here], uint8_t *color, uint8_t wait)` (Line 106).

Example - create a 'Draw' matrix similar to creating a 'ColorMap' like above:

`uint8_t Draw1[NumberOfRows][NumberOfColumns] = {`

`//0 1  2  3  4`

`{1, 0, 0, 0, 9}, //0`

`{2, 0, 0, 0, 8}, //1`

`{3, 4, 4, 4, 5}, //2`

`};`

With a Draw matrix defined, the function can be easily called (like this: `CustomDrawColor(Draw1, Y, 1000);`) to change the LEDs in the locations not represented by '0' to the color represented by variable 'Y'. The code will wait 1 second between each change, change the LEDs in row 2 columns 1 2 and 3 at the same time, and waiting 3 seconds between the change of row 2 column 4 and row 1 column 4.

### CustomDrawMatrix

The same as the CustomDrawColor function, but it allows the user to input a ColorMap. Now you can decide the order LEDs change, and what color each one changes to! This function is called similarly, but in place of the color variable input a ColorMap: `CustomDrawMatrix(number matrix, ColorMap, wait time);` _Make sure in the function declaration you change the number of columns to match the_ `NumberOfColumns` _defined at the beginning of the code:_ `void CustomDrawMatrix(uint8_t Draw[][edit this number here], uint8_t *ColorMap[][edit this number here also], uint8_t wait)` (Line 138).

Example - using our Draw and ColorMap matrices defined above with a delay of 50 milliseconds: `CustomDrawMatrix(Draw1, ColorMap1, 50);`


The CustomDraw functions work similarly to the LightEmUp function. They contain an extra for loop that counts up. For each value, every coordinate of the 'Draw' matrix is checked - if the value equals the counter a change is made, if not then nothing happens. On the very first run before the counter is incremented, the maximum value of the 'Draw' matrix is found and set as the value to count to (as long as it is not higher than NUM_LEDS).

### A Final Note
The ColorMap matrices are not memory efficient, so I recommend only using them to change a large amount of pixels/LEDs at once. Changing one LED at a time is much more efficient, but also more time consuming and harder to visualize. Find out what works best for you, I hope you find this code useful and make some great art with it!