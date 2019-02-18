### Questions and Answers

**What happens if I define less LEDs (NUM_LEDS) than I try to assign?**
_Nothing happens. If an assignment is out of bounds the LEDs won't update and maintain their previous state. No error is thrown. I have added code that causes the out of bounds assignments to wrap back to the beginning of the matrix and write to the LEDs there. This allows the LEDs to continue updating, and should also be useful in debugging how far above NUM_LEDS you tried to assign._

**What happens if I define more LEDs than I assign?**
_Your matrix will display normally, even if you have defined more LEDs than your LED strip has._

**What happens if I assign less rows/columns than I define at the start?**
_The unassigned rows/columns have their LEDs default to blue. Example: I define 10 rows and 15 columns, but only assign 3 rows and 14 columns. The outermost 7 rows and 1 column will light up blue in your matrix._

**What happens if I define less rows/columns than try to use in my 'ColorMap' or 'Draw' matrix?**
_The program will give an error and will not upload to the Arduino._

**What happens if I define less columns than is set as parameters in the functions 'LightEmUp', 'CustomDrawColor', or 'CustomDrawMatrix'?**
_The program will give an error and will not upload to the Arduino._
