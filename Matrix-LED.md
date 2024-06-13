# WS28XX matrix LED panel

## Goal

To display text on an eye catching display for the arcade cabinet.

## Process

We proposed different ideas including a TV, [LCD screens](https://www.aliexpress.com/item/1005004590618405.html), prebuilt LED matrixes.

### TV

The idea of the TV was quickly thrown out due to its size and practicality.

### LCD Screen

This would have been possible but due to the cost this was not looked at.

### Prebuilt LED matrix

The Polytech does have some LED matrix panels. These are single colour (red) and it would have involved cables being made up and a separate microcontroller controlling the matrix panels. 

### WS2812 LED strips

This was chosen in the end due to its low cost and easy coding. There are neopixel libraries available for the Ardunio family of microcontrollers.

## Coding

The code receives two different strings from the serial ports. The colour string starts with a C# (eg. C#FF00BA) and the text begins with T. The C# and T are removed from the string before proceeding. If the Serial string does not begin with either then it is ignored.
The colour string must proceed first otherwise the text displayed will be the colour of the last string displayed.
The Baud rate is 115200 baud and there is a serial timeout of 500ms. This means that there must be a pause of at least 500ms between each serial command sent to the Arduino. 
At this stage the brightness is hard set in the [code](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/blob/ac2c31c4959df9cc54cfa1fb66f4e0c7f3e0cb33/led-marquee-ws28xx/showcase/neomatrix.ino#L6).

## Assembly

- There is a black rectangle 3 pin plug that plugs into the matrix at the top of the cabinet. It can only plug into one end of the matrix.
- The USB cable must be plugged into the PC in order to get serial data from the application in order for the matrix to display text. The format is "C#000000" for the colour of the text, "TXXXXXXXXX" for the text to be displayed.
- The power cable must also be plugged in as that powers the matrix LED's.

If you wish to display a fixed message for demonstration purposes, there is a sample script [here](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/blob/main/led-marquee-ws28xx/showcase/showcase.ino). The text displayed is [here](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/blob/ac2c31c4959df9cc54cfa1fb66f4e0c7f3e0cb33/led-marquee-ws28xx/showcase/showcase.ino#L47). The text colour is randomly chosen.

### Layout
![hardware](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/4483969/ec9d8dea-aca9-42c7-8686-c84f1f03a6d1)
![20240606](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/4483969/2f9f2225-d880-4270-b0e2-56c84d4abc44)



## Progress

### Initial Prototype

![20240328_141611](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/4483969/41d65dc5-a205-4d2c-bfe1-064890db64c4)

https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/17f17998-0a13-4b41-be2b-eb0682533d9d

### Working text

https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/4483969/1d421c58-e983-4670-9a54-7bfcf41fd6cc

## Future

### Images. The current display is capable of displaying images. The limitation is the number of LED's in the matrix (8x45). 

### Larger Display
The neopixel library is capable of handling more LED pixels and the marquee is setup that more led's can be connected in series to make a larger display.


## Research

- https://github.com/AaronLiddiment/LEDText
- https://github.com/FastLED/FastLED
- https://jorgen-vikinggod.github.io/LEDMatrix/
- https://www.instructables.com/Custom-16x8-Ws2812-Matrix-Project/

There are multiple sites doing something similar but nothing combined. The goal is to combine different sources into a project that will work.

<strike>
For the F3.75-MS-16S-V1.3

- https://hackaday.io/project/27106-internet-controllable-led-message-marquee
</strike>