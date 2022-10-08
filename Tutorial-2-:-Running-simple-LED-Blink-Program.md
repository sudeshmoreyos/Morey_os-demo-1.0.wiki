In this tutorial we will learn how to run an example code named Led Blink on an Arduino Board. We are yet to get started to write a code in Morey_os operating system. This tutorial only aims to compile an example program and run on an Arduino Uno hardware. 

Pre-Requisites:

1. You should have installed all essentials tools and utilities for Morey_os. Refer [Tutorial-1](https://github.com/sudeshmoreyos/Morey_os-demo-1.0) for the same.

2. You should have an Arduino Uno Board.

The steps to run our first program is as follows : 

1. Connect Arduino Uno to your PC.
2. Go to Device Manager -> Ports(COM & LPT) and check for COM port to which Arduino Uno is connected.
<img width="221" alt="tut2-1" src="https://user-images.githubusercontent.com/108395648/194703295-6212c43f-b99a-4f05-ada0-a888fccace7f.png">

As shown above, Arduino Uno is connected to COM3. Similarly check com port of your Arduino Uno.

3. Next open git bash. Assuming that morey_os is saved in C drive, change directory to C:\Morey_os-demo-1.0\examples\board-examples\arduino-uno\led-blink by typing command : cd "C:\Morey_os-demo-1.0\examples\board-examples\arduino-uno\led-blink"

4. Then make led_blink code by typing : make

5. Next step is programming the code into Arduino Uno. This can be done by typing command : make program PROGRAMMER=arduino PORT=COM3

You should write the same com port where your arduino uno is connected to your PC.

6. Now Led 13 of your Arduino should be blinking. You can also connect and LED to pin A0 of Arduino. Both LEDs will blink together. Congratulations you have implemented your first Morey_os code!


