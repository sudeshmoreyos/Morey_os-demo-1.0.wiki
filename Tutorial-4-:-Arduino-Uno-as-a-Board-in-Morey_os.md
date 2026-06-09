[Home](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki) [<<Prev](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-3-:-Understanding-Morey_os-coding-style) 4 [Next>>](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-5-:-Digital-Input-Output-driver)

In this tutorial, we will take an overview of the **Arduino Uno** board before exploring the different drivers supported by **Morey_os**. The **Arduino Uno** is one of the most popular open-source embedded system development boards in the world. At its core, the **Arduino Uno** is essentially an extension board built around the **ATmega328P** microcontroller. It comes with a preloaded bootloader, which allows the microcontroller to be programmed through its **UART/Serial** interface without requiring an external programmer. The board also includes a **USB-to-Serial converter** chip, making it easy to connect the **Arduino Uno** to a PC through a USB port for programming and serial communication.

In order to write a code for **Arduino Uno** board in **Morey_os**, we only need to consider followings points

1. adding a line in **Makefile** : 
```
BOARD = ARDUINO_UNO
```

<img width="177" alt="makefile" src="https://user-images.githubusercontent.com/108395648/201204835-e2a94660-fea5-4d31-bd28-6c85c73fb1fb.png">

2. Choose pins of **Arduino Uno** as under : 

pin0  
pin1  
pin2  
pin3  
pin4  
pin5  
pin6  
pin7  
pin8  
pin9  
pin10  
pin11  
pin12  
pin13  
pinA0 or pina0 or pin14  
pinA1 or pina1 or pin15  
pinA2 or pina2 or pin16  
pinA3 or pina3 or pin17  
pinA4 or pina4 or pin18  
pinA5 or pina5 or pin19  

<img width="237" alt="arduino" src="https://user-images.githubusercontent.com/108395648/201206832-d104c4d5-bcab-4498-8134-2272139afce7.png">

**Thats it! And we are good to start programing for Arduino Uno board!**

[Home](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki) [<<Prev](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-3-:-Understanding-Morey_os-coding-style) 4 [Next>>](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-5-:-Digital-Input-Output-driver)

