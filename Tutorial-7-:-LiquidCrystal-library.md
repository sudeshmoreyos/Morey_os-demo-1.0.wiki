In this tutorial, we will explore LiquidCrystal.h library. Let us first take a brief introduction of an Alphanumeric LCD. 

# 1. Introduction to Alphanumeric LCD

Wikipedia defines a [Liquid Crystal Display](https://en.wikipedia.org/wiki/Liquid-crystal_display) as "A liquid-crystal display (LCD) is a flat-panel display or other electronically modulated optical device that uses the light-modulating properties of liquid crystals combined with polarizers. Liquid crystals do not emit light directly, instead using a backlight or reflector to produce images in color or monochrome." An alphanumeric LCD can display only alphanumeric characters and no images. Also it is monochrome. A typical 16x2 LCD looks like as shown below : 

<img width="501" alt="lcd" src="https://user-images.githubusercontent.com/108395648/202993219-0641cd98-9787-4e57-9550-c3945e622976.png">

16x2 here means we can display 32 alphaumeric characters on this LCD. Also it has 2 rows and 16 columns. There are many variants available like 8x1, 8x2, 16x1, 20x4, etc. As shown above it has 16 pins named below : 

pin-1 : Gnd

pin-2 : Vcc

pin-3 : Contrast

pin-4 : RS

pin-5 : RW

pin-6 : EN

pin-7 : Data0

pin-8 : Data1

pin-9 : Data2

pin-10 : Data3

pin-11 : Data4

pin-12 : Data5

pin-13 : Data6

pin-14 : Data7

pin-15 : Backlight+

pin-16 : Backlight-

Vcc and Gnd pins are used to power up the LCD. Contrast pin is used to control intensity of displayed text on LCD. RS, RW, EN are control pins. Data0 to Data7 are data pins to communicate with LCD. Backlight+ and Backlight- are used to optionally glow backlight of the LCD.

# 2. Liquid Crystal Wiring connections

In order to display text on LCD, we need to first connect it with controller/Board. As discussed before LCD has three control pins and eight data pins.  In standard wiring connections, we need to connect all control pins plus data pins. That uses total 11 pins of controller/board. Using these many pins wastes lots of controllers pins. Hence a different option is used, in which only 6 pins are required, namely 

# 3. LiquidCrystal Library

To include LiquidCrystal header file in your code, you need to add following lines in your code :

#include "lib/LiquidCrystal.h"

You can also find sources for LiquidCrystal library here [LiquidCrystal Lib](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/tree/main/os/lib)

This Lib supports following initialization and functions :

## 1. Liquid Crystal Struct initialization

First step is to initialize the Liquid Crystal structure, which holds the essential data required by SevenSegment lib functions. Initialization is done as follows :

SevenSegment_t seg1={D0,D1,D2,D3,D4,D5,D6,D7};


