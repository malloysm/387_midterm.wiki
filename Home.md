# ECE387 Midterm
# WS2812B LED Strip interfaced with Arduino


## Abstract

This project provides a tutorial on interfacing a WS2812B LED Strip with and Arduino to create a custom sized LED Matrix, which will allow the user to display pixel art and simple animations (i.e. Christmas Light displays).


## Background

The project makes use of the [FastLED](http://fastled.io/) library, which has been extensively developed and provides many example programs - in addition to many user created tutorials and code available online. The majority of these are for using the LED strip conventionally: from back-lighting to pulsing color displays. For this reason I decided not to create a tutorial using the LED strip conventionally. Instead, I decided to pursue using it to create a custom matrix. The available demo matrix code is not very straightforward and includes an example that makes it very difficult to tell how the matrix works. It is also intended for typical color pattern display. As such, it is not great for creating pixel because it requires setting each LED individually. I have created a visual way to assign colors to a matrix of LEDs that is straightforward and easy to use.

## Other Helpful Tutorials

I read through these tutorials to familiarize myself with using an WS2812B LED strip with an Arduino. I also played around with the example programs included in the FastLED.h library, which was even more useful for understanding how to interface the strip with the Arduino.

* Link1
* Link2