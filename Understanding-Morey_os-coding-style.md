In this tutorial we will learn how to write a program from scratch using Morey_os Embedded Operating System. To write a program we need to create three files :
1. Makefile
2. config.h
3. user_code.c

<img width="944" alt="folder" src="https://user-images.githubusercontent.com/108395648/197817568-7c415fa5-3f32-4f53-8b60-4f5fd1e12ec9.png">


In order to create, write, edit and save above mentioned files, we will need a file editor software. We recommend to use Notepad++ text editor software because of its many useful features. Latest version of Notepad++ may be downloaded from here : [Notepad++](https://notepad-plus-plus.org/downloads/). However any other text editor software like notepad, wordpad, etc can also be used.

Let us understand the process to write all these files :

### 1. How to write a **Makefile** :

1. In order to compile the program Morey_os make use of **make** utility. **make** utility combines all required toolchains and create an executable file from Morey_os compatible source codes. Makefile is an essential file for **make** utility to find all dependencies and rules to compile a code. Writing a complete Makefile is a complex task in itself. Thankfully most of these complexity is already managed by Morey_os. Only bare minimum basic configurations/commands has to be written by the coder. So to create a Makefile, we need to create a file and name it as "Makefile". Please note this file should not have any extension. The content of a typical Makefile is under:

**PROJECT = led-blink**

**MOREY_OS_PATH = ../../../..**

**BOARD = ARDUINO_UNO**

**include $(MOREY_OS_PATH)/Makefile.include**

<img width="571" alt="makefile" src="https://user-images.githubusercontent.com/108395648/197802060-44c85ea9-f834-4b3c-a68b-0247b37c01dd.png">

2. Let us understand each line of makefile as mentioned above. 

line-1 : **PROJECT** is a Macro ( a Compiler Variable ) which should hold the name of user code that has to be compiled. User code here is **led-blink**. Equal **=** operator is used to assign the value to Macro **PROJECT**

line-2 : **MOREY_OS_PATH** is a Macro which should hold the path to Morey_os root folder. In this case Morey_os root directory is located four level up to the current directory. Hence value assigned to **MOREY_OS_PATH** Macro is **../../../..**

line-3 : **BOARD** holds the name of board to be programmed. In above case Board used is **ARDUINO_UNO**. Please note **ARDUINO_UNO** should be in all capital letter.

line-4 : This is a default line and must be included as the last line of Makefile. User should not make any changes to this line.

Thus in makefile we provide three parameters to make utility, 1) Project file name that has to be compiled 2) Path of root directory of Morey_os 3) Board name. Please all Macro names are in CAPITAL letters. As a convention, Morey_os defines all pre-defined Macros in Capital letters only.

3. Morey_os can also be used to write program directly for a controller. In such case makefile typically looks like :

PROJECT = led-blink

MOREY_OS_PATH = ../../../..

ARCH = AVR_MEGA

CONTROLLER = MEGA8

include $(MOREY_OS_PATH)/Makefile.include

<img width="580" alt="makefile-2" src="https://user-images.githubusercontent.com/108395648/197814838-ffe3743b-9f01-4e04-9b2c-0da1d16613c2.png">

So in this case, instead of **BOARD** Macro, **ARCH** and **CONTROLLER** is defined. **ARCH** Macro holds the name of controller family while **CONTROLLER** Macro holds the name of target controller. In above example, **ARCH** is AVR MEGA family, while controller is **MEGA8 (Atmega8)**

### 2. How to write config.h file

