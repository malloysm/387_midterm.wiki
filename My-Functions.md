XY

I did not make this function, it is from the `XYmatrix.ino` example code that is included in the FastLED library. However, I did modify it slightly.

The function is called like this: `XY(row number, column number)`. This takes the matrix coordinates of an LED (counting from the upper left corner of the matrix) and converts it to corresponding LED number. This is done by first checking if the layout of the matrix is serpentine or not, and then performing a simple calculation. I added some simple code that you can use to shift the output value in case your first row is not the same length as the rest of your matrix. I also added a check, using modulo, that will not allow a value higher than `NUM_LEDS` to be returned (instead it is wrapped back to 0), which is useful with shifting and prevents overflow.

This function is typically used within the FastLED function `leds[  ]` to assign a color to an LED.
Example, sets LED in row 1, column 3 to Red: `leds[XY(1,3)] = CRGB(255,0,0);`


LightEmUp

This function takes a 'ColorMap' matrix, assigns the colors to the respective LED using the XY function, and then applies the changes once all LEDs are assigned using `LED.show();` This implemented using for loops to cycle through each coordinate in the matrix. Pointers are used to find the RGB values to be used in color assignment. _Make sure in the function declaration you change the number of columns to match the_ `NumberOfColumns` _defined at the beginning of the code:_ `void LightEmUp(uint8_t *ColorMap[][this number here])` (Line 81).

A '**ColorMap**' is my term for a matrix whose values point to the memory location of the user defined colors. This allows the user to visually map their pixel art in matrix form. For example, where `NumberOfRows=3` and `NumberOfColumns=5`, and the user has assigned the variables `R`, `B`, and `G` as arrays of 3 numbers 0-255:
`uint8_t *ColorMap1[NumberOfRows][NumberOfColumns] = {

{R, R, B, B, B},

{B, B, B, B, B},

{G, G, G, G, G},

};` 

With a ColorMap defined, the function can be easily called: `LightEmUp(ColorMap1);` which finds and assings color values with the code: `CRGB(*(ColorMap[row][column]),*((ColorMap[row][column])+1),*((ColorMap[row][column])+2));`
A value in the ColorMap matrix points to the memory location of the user defined color. The value at this location is accessed to determine the R value. Adding 1 to the location allows the G value to be recovered, and 2 for B.

