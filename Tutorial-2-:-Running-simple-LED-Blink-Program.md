[Home](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki) [<<Prev](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-1-:-Installation-(AVR-Mega-series-controllers)) 2 [Next>>](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-3-:-Understanding-Morey_os-coding-style)

In this tutorial, we will learn how to run an example program called [led-blink](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/tree/main/examples/board-examples/arduino-uno/led-blink) on an **Arduino Uno** board. We have not yet covered how to write code in the **Morey_os** operating system, that will be addressed in later tutorials. The objective of this tutorial is to compile and run an existing example program on **Arduino Uno** hardware.

## Pre-Requisites:

1. Ensure that all essential tools and utilities required for **Morey_os** are installed. Refer to [Tutorial-1](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-1-:-Installation-(AVR-Mega-series-controllers)) for the same.
2. You should have an **Arduino Uno** Board with you.
3. Install the **Arduino IDE** on your PC to set up the necessary drivers for the Arduino Uno board. However, we will not be using **Arduino IDE** anywhere in **Morey_os**.

## The steps to run our first program is as follows : 

1. Connect **Arduino Uno** to your PC.
2. Go to **Device Manager -> Ports(COM & LPT)** and check for **COM Port** to which **Arduino Uno** is connected.
<img width="221" alt="tut2-1" src="https://user-images.githubusercontent.com/108395648/194703295-6212c43f-b99a-4f05-ada0-a888fccace7f.png">

As shown above, **Arduino Uno** is connected to **COM3**. Similarly check COM Port of your Arduino Uno.

3. Open **git bash**. Assuming that **Morey_os** is saved in C drive, change directory to **C:\Morey_os-demo-1.0\examples\board-examples\arduino-uno\led-blink** by typing command : 

```
cd "C:\Morey_os-demo-1.0\examples\board-examples\arduino-uno\led-blink"
```

![git bash-1](https://user-images.githubusercontent.com/108395648/197752888-b37a1626-460d-4c23-b1b5-19d1593e555a.jpg)


4. Compile **led-blink** code by typing :

```
make
```

<img width="960" alt="git bash-2" src="https://user-images.githubusercontent.com/108395648/197753287-89983ca8-2fdd-4dde-aa59-52e0be3203bf.png">


5. Program the **Arduino Uno** board with the code by typing the following command: 

```
make program PROGRAMMER=arduino PORT=COM3
```

Please note **PROGRAMMER** and **PORT** must be in capital. You should write the same **COM port** where your **Arduino uno** is connected on your PC.

<img width="547" alt="git bash-3" src="https://user-images.githubusercontent.com/108395648/197753988-a278d308-214c-49f9-a364-3edee6ff45e8.png">


6. **LED** connected to **PIN13** of your **Arduino Uno** board should start blinking. You can also connect an **LED** to **pin A0** of Arduino. Both LEDs will blink together. 

**Congratulations you have implemented your first Morey_os code!**

Let us now understand the implementation of **led-blink** example in detail by referring to [Tutorial-3](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-3-:-Understanding-Morey_os-coding-style)

[Home](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki) [<<Prev](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-1-:-Installation-(AVR-Mega-series-controllers)) 2 [Next>>](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-3-:-Understanding-Morey_os-coding-style)

