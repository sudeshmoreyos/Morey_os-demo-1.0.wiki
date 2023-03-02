This library is used to implement Seven-Segment multiplexing. The pre-requisite for this library is [SevenSegment](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-6-:-SevenSegment-Library) Library.

# 1. Introduction to Seven Segment Multiplexing

As we learned in [SevenSegment Library](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-6-:-SevenSegment-Library), we need 8 digital outputs to control a single seven segment. There are many applications where we will need more than one seven segments. For example a digital clock, in which we will need at least four seven segments to display hour and minute digits. Which means we will require 8 x 4 = 32 digital outputs. While our Arduino Uno has only 20 pins. So it wont be possible to implement digital clock using Arduino Uno. So how to solve this problem? Seven Segment multiplexing is our answer to this problem.

By multiplexing seven-segment displays the number of pins required to drive the displays can be reduced. In this scheme we connect seven segments as shown below :

![image](https://user-images.githubusercontent.com/108395648/222496697-c6680530-e587-4447-be8e-06101ac35a27.png)

As shown above a pins of all seven segments are connected together. Similary b, c, d, e, f , g and h  pins are connected together. While the common pins of each seven segments are kept independent. Eight pins i.e. a, b, c, d, e, f, g and h pins are connected to eight digital outputs while rest four common pins are connected to other four independent digital pins. So instead of 32 pins we required only 8 + 4 = 12 digital pins. Effectively we saved 20 pins.

The basic principal of operation is that we glow one seven segment at a time. So if we have to display 1234 on the seven segments, 

1. we first display 1xxx, where x indicates segment is off
2. Then we display x2xx
3. then xx3x
4. finally we display xxx4
5. then again we display 1xxx
6. And process continues.

But this on/off switching of each segment is so fast that our eyes gets the illusion that all four seven segment on simultaneously. However to implement the coding of seven segment multiplexing is bit complex. Further multi-tasking becomes even difficult when we write code for multiplexing. SevenSegmentMulti library effectively solves this problem. Typical connections with Arduino Uno is as follows : 

![image](https://user-images.githubusercontent.com/108395648/222496403-ce504768-8f8d-4de8-be15-7fcb57bc4154.png)

# 2. SevenSegmentMulti Library

SevenSegmentMulti Library uses [SevenSegment Library](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-6-:-SevenSegment-Library) library and [TimerDelay Driver](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial_10-:-TimerDelay-Driver). Kindly refer these before proceeding further in this tutorial.

To include seven segment multiplexing header file in your code, you need to add following lines in your code :

#include "lib/SevenSegmentMulti.h"
#include "TimerDelay.h"

Since SevenSegmentMulti needs TimerDelay lib, hence its header must also be included. However, SevenSegment lib is included by default. You can also find sources for SevenSegmentMulti library here [SevenSegmentMulti Lib](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/tree/main/os/lib)

This Lib supports following initialization and functions :

## 1. Seven Segment Multiplexing Initialization

First step is to initialize three variables 1) Seven segment structure 2) Seven segment multi structure and 3) Array containing common pins. These variables holds the essential data required by SevenSegmentMulti lib functions. Initialization is done as follows :

`SevenSegment_t seg1 = {pin2,pin3,pin4,pin5,pin6,pin7,pin8,pin9};`

`SevenSegmentMulti_t multi_seg1;`

`mos_uint8_t seg_pins1[4] = {pinA0, pinA1, pinA2, pinA3};`

In above declaration, first we have created a struct of type SevenSegment_t. We have assigned digital pins to struct which should be connected to Seven segment display in segment order A, B, C, D, E, F, G and H. This structure should be defined above setup function. Then we created a struct of type SevenSegmentMulti_t. This struct will hold all data needed by SevenSegmentMulti functions. And lastly we created an array seg_pins, which holds the digital pins connected to common pins of Seven Segments. 

## 2. SevenSegmentMulti_begin





