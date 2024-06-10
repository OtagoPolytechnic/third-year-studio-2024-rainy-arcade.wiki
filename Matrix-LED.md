# WS28XX matrix LED panel

## Goal

To try and get an Arduino to receive serial data and output it to a matrix of WS2812 LED's.

## Coding

The code receives two different strings from the serial ports. The colour string starts with a C# (eg. C#FF00BA) and the text begins with T. The C# and T are removed from the string before proceeding. If the Serial string does not begin with either then it is ignored.
The colour string must proceed first otherwise the text displayed will be the colour of the last string displayed.

## Assembly

There is a black rectangle 3 pin plug that plugs into the matrix at the top of the cabinet. It can only plug into one end of the matrix. The USB cable must be plugged into the PC in order to get serial data from the application in order for the matrix to display text. The power cable must also be plugged in as that powers the matrix LED's.

### Layout
![hardware](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/4483969/ec9d8dea-aca9-42c7-8686-c84f1f03a6d1)
![20240606](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/4483969/2f9f2225-d880-4270-b0e2-56c84d4abc44)



## Progress

### Initial Prototype

![20240328_141611](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/4483969/41d65dc5-a205-4d2c-bfe1-064890db64c4)

https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/17f17998-0a13-4b41-be2b-eb0682533d9d

### Working text

https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/4483969/1d421c58-e983-4670-9a54-7bfcf41fd6cc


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