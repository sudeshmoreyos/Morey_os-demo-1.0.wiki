In this tutorial we will learn how to implement **SevenSegment** library of **Morey_os**. In previous tutorial i.e. [Tutorial-5](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-5-:-Digital-Input-Output-driver) we learned about **Digital Driver**. Let me explain the basic difference between a **driver** and a **library**. **Driver** is a hardware functionality and mostly generic in nature. While **library** is usually written to control some specific external interface that may or may not use driver functionality. 

For example, in this tutorial we will learn how to display digits/characters on seven segment display. Digital driver is used to use input output functionality of a controller. We can display different digits on a seven segment display by simply switching on and off different segments. If we wish to display digit 2 on seven segment display, we just need to know which segments to glow and which not. So Digital driver functionality is sufficient for us to control a seven segment display. However, if we use SevenSegment library, it provides functions to directly display digit 2. We don't need to worry about which segment to switch on or off, SevenSegment library functions manage all that. Effectively for seven segment application, our task becomes much easier compared to using only Digital driver functions.

# 1. Introduction to Seven Segment Display

Before we discuss more about Seven segment library, let us take a brief introduction of seven segment display. Wikipedia defines seven segment as "A seven-segment display is a form of electronic display device for displaying decimal numerals that is an alternative to the more complex dot matrix displays" [link](https://en.wikipedia.org/wiki/Seven-segment_display). A typical seven segment display looks something like below :

<img width="279" alt="Seven Segment-1" src="https://user-images.githubusercontent.com/108395648/202904681-a0d7e270-db4c-4e9a-af1f-7ad14f7f846b.png">

A Seven segment display has Seven Segments shown above as a, b, c, d, e, f, g plus one dot h. By combining the on off of these different segments, we can display different digits or some limited set of characters as well. These segments are available in different sizes and colors. Typically it has ten pins, eight for segments a to h and two as common pins. Electrically, there are two types of seven segment displays, Common Cathode and Common Anode. Both these types differ in the electrical arrangement of Segment LEDs as shown below : 

![Seven Segment-2](https://user-images.githubusercontent.com/108395648/202904998-cdc1d3f5-b10e-4c2f-a275-b73f83fe04bd.png)

As you can see that, in the Common Cathode display, the negative terminals of all segments are connected to common pins and vice versa for common Anode. So if we wish to glow segment A, in common cathode we need to connect Seg A pin to positive supply while common pin to ground with a resistance in series at any of the common pins. And vice versa for Common Anode seven segment display. Typical electrical connections of a common cathode Seven segment display with a Arduino Board is shown below : 

<img width="466" alt="arduino connection" src="https://user-images.githubusercontent.com/108395648/202906047-22b49492-57f9-4393-a106-cbc184f6d961.png">
 
Segments A to H are connected to pin0 to pin7 and common pin is connected to gnd with resistance in series. Resistance value is typically 100 ohm. While in case of common Anode connections should be like : 

<img width="547" alt="arduino connection-2" src="https://user-images.githubusercontent.com/108395648/202906396-ff6e6854-342e-4dfb-87a8-503c4575afa1.png">

Only difference here is that, common pin of common anode segment is connected with 5V supply.

# 2. Seven Segment Library

To include seven segment header file in your code, you need to add following lines in your code : 

**#include "lib/SevenSegment.h"**
 
You can also find sources for SevenSegment library here [SevenSegment Lib](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/tree/main/os/lib)

 This Lib supports following initialization and functions : 

## 1. Seven Segment struct initialization

First step is to initialize the seven segment structure, which holds the essential data required by SevenSegment lib functions. Initialization is done as follows : 

**SevenSegment_t seg1={D0,D1,D2,D3,D4,D5,D6,D7};**

In above declaration we are creating a struct of type SevenSegment_t. Also we are assigning digital pins to struct which should be connected to Seven segment display in segment order A, B, C, D, E, F, G and H. This structure should be defined above setup function. Sometimes it is possible that we don't want to connect all eight digital pins to seven segment display. For example, in some application if we don't need to display dot segment, there is no point to connect any digital pin to segment pin H. In that case we can define struct as : 

**SevenSegment_t seg1={D0,D1,D2,D3,D4,D5,D6,NOT_USED_PIN};**

So SevenSegment functions will simply skip that pin and you can save digital pins of your controller or board. Please note that NOT_USED_PIN can be used for any or all segments of the display.

## 2. SevenSegment_begin

Declaration : 

**void SevenSegment_begin (struct seven_segment_struct * seven_segment_obj, mos_uint8_t segment_type);**

After SevenSegment_t struct initialization, first function that must be used is SevenSegment_begin. This function has two inputs. First is SevenSegment_t struct pointer and second is segment type which can be either **ANODE** for common anode or **CATHODE** for common cathode segment. This function assigns seven segment type to its struct variable and also initializes all digital pins used as output. Function is usually declared in setup function as : 

void setup {

**SevenSegment_begin(&seg1,CATHODE);**

}

## 3. SevenSegment_print

Declaration : 

**void SevenSegment_print (struct seven_segment_struct * seven_segment_obj, mos_uint8_t digit);**

This function is used to print digits on seven segment display. It has two inputs, first is SevenSegment_t struct pointer and other one is digits to be displayed. Digits that can be displayed using this function is as follows : 

DIGIT0 or 0 or 0x00

DIGIT1 or 1 or 0x01

DIGIT2 or 2 or 0x02

DIGIT3 or 3 or 0x03

DIGIT4 or 4 or 0x04

DIGIT5 or 5 or 0x05

DIGIT6 or 6 or 0x06

DIGIT7 or 7 or 0x07

DIGIT8 or 8 or 0x08

DIGIT9 or 9 or 0x09

DIGITA or 10 or 0x0A

DIGITB or 11 or 0x0B

DIGITC or 12 or 0x0C

DIGITD or 13 or 0x0D

DIGITE or 14 or 0x0E

DIGITF or 15 or 0x0F

DIGIT_DOT or 16 or 0x10

DIGIT_DASH or 17 or 0x11

DIGIT_BLANK or 18 or 0x12

## 4. SevenSegment_printDot

Declaration : 

**void SevenSegment_printDot (struct seven_segment_struct * seven_segment_obj, mos_uint8_t digit);**

This function is same as SevenSegment_print with only difference that along with digit or hex character, Dot is also displayed. This function will be useful to display decimal values on the display.


## 5. SevenSegment_printReverse

Declaration : 

**void SevenSegment_printReverse (struct seven_segment_struct * seven_segment_obj, mos_uint8_t digit);**

This function is same as SevenSegment_print with only difference that digits or hex characters are displayed upside down. This function will be useful to display upside down or reversed digits. An example application could be Digital clock implementation using four seven segment displays. In order to implement ':' between Hour digits and Minute digits we need to reverse at least one Seven Segment display. This function will be helpful to display digits on such reversed display.

## 6. SevenSegment_printDotReverse

Declaration : 

**void SevenSegment_printDotReverse (struct seven_segment_struct * seven_segment_obj, mos_uint8_t digit);**

This function is same as SevenSegment_printReverse with only difference that along with reversed/upside down digits or hex characters dot is displayed. This function will also be useful to display digits in Digital clock like examples as discussed previously.

## 7. SevenSegment_customPrint

Declaration : 

void SevenSegment_customPrint (struct seven_segment_struct * seven_segment_obj, \

mos_uint8_t custom_data_pin_a, mos_uint8_t custom_data_pin_b, mos_uint8_t custom_data_pin_c, mos_uint8_t custom_data_pin_d, \

mos_uint8_t custom_data_pin_e, mos_uint8_t custom_data_pin_f, mos_uint8_t custom_data_pin_g, mos_uint8_t custom_data_pin_h);

The last function of this library is SevenSegment_customPrint. If user wish to display symbols other than digits or hex characters or special symbols like dot, minus or blank, he/she can use this function to display customs symbols. This function has 9 inputs. First input is SevenSegment_t struct pointer, and rest inputs are 1 ( on ) or 0 ( off ) state of segments A to H. Please note values other than 0 or 1 are invalid and will be treated as 1. 

# 2. SevenSegment lib Example Code

Let us now check an example code named [seven-segment-counter.c](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/tree/main/examples/board-examples/arduino-uno/seven-segment) that can be found in example folder ([examples/board-examples/arduino-uno/seven-segment](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/tree/main/examples/board-examples/arduino-uno/seven-segment)). It implements two seven segment counters. First seven segment is common cathode while other one is common anode. The code is as follows :


***

// Declare here all header files used in the code.h , OS related files are included by default

#include "morey_os.h"

#include "lib/sevensegment.h"

SevenSegment_t seg1={D0,D1,D2,D3,D4,D5,D6,D7},seg2={C0,C1,C2,C3,C4,C5,B0,B1};

// Declare all initialization functions of controller peripherals in the setup function below

void setup(void)

{    

	SevenSegment_begin(&seg1, ANODE);

	SevenSegment_begin(&seg2, CATHODE);

}

// Delcare all processes here

PROCESS(SEVEN1,"SEVEN-1");

PROCESS(SEVEN2,"SEVEN-2");

// Delcare autostart  processes here. Atleast one process must be autostarted;

AUTOSTART_PROCESSES(&SEVEN1, &SEVEN2);

PROCESS_THREAD(SEVEN1)

{

  // Declare all variables here, please read documentation to understand 

  // which variables should be declared as static variables            

   static int i=0;

  // Process starts here  

  BEGIN();

  while(1)

  {

	for(i=0; i<16; i++)

	{

		SevenSegment_print(&seg1, i);

		DELAY_SEC_PRECISE(0.5);

	} 

    for(i=0; i<16; i++)

	{

		SevenSegment_printDot(&seg1, i);	

		DELAY_SEC_PRECISE(0.5);

	}

    for(i=0; i<16; i++)

	{

		SevenSegment_printReverse(&seg1, i);

		DELAY_SEC_PRECISE(0.5);

	}

    for(i=0; i<16; i++)

	{

		SevenSegment_printDotReverse(&seg1, i);

		DELAY_SEC_PRECISE(0.5);

	}

	SevenSegment_customPrint(&seg1,1,0,0,0,0,0,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg1,0,1,0,0,0,0,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg1,0,0,1,0,0,0,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg1,0,0,0,1,0,0,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg1,0,0,0,0,1,0,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg1,0,0,0,0,0,1,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg1,0,0,0,0,0,0,1,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg1,0,0,0,0,0,0,0,1);

	DELAY_SEC_PRECISE(0.5);

  }

  // process ends here

  END();

}

PROCESS_THREAD(SEVEN2)

{

  // Declare all variables here, please read documentation to understand 

  // which variables should be declared as static variables            
 
  static int i=0;
 
 // Process starts here  
 
 BEGIN();    

  while(1)
 
 {

	for(i=0; i<16; i++)

	{

		SevenSegment_print(&seg2, i);

		DELAY_SEC_PRECISE(0.5);

	} 

    for(i=0; i<16; i++)

	{

		SevenSegment_printDot(&seg2, i);	

		DELAY_SEC_PRECISE(0.5);

	}

    for(i=0; i<16; i++)

	{

		SevenSegment_printReverse(&seg2, i);

		DELAY_SEC_PRECISE(0.5);

	}

    for(i=0; i<16; i++)

	{

		SevenSegment_printDotReverse(&seg2, i);

		DELAY_SEC_PRECISE(0.5);

	}	

	SevenSegment_customPrint(&seg2,1,0,0,0,0,0,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg2,0,1,0,0,0,0,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg2,0,0,1,0,0,0,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg2,0,0,0,1,0,0,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg2,0,0,0,0,1,0,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg2,0,0,0,0,0,1,0,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg2,0,0,0,0,0,0,1,0);

	DELAY_SEC_PRECISE(0.5);
	
	SevenSegment_customPrint(&seg2,0,0,0,0,0,0,0,1);

	DELAY_SEC_PRECISE(0.5);
	
  }

  // process ends here

  END();

}


***
