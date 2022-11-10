In Morey_os **Digital.h** is the first driver that we are going to learn about. In order to use this driver we need to include header file : 

**#include "Digital.h"**

Please note D is capital, while all other letters are in small letters.

Digital driver supports following functions : 

**1. Digital.pinmode(pin,direction);**

**2. Digital.write(pin,value);**

**3. Digital.read(pin);**

### 1. Digital.pinmode(pin,direction);

This function is used to set the direction of a digital pin of a controller or a Board. It has two inputs i.e. pin number and pin direction.
pin direction can be : **OUTPUT** and **INPUT**. Some boards or platforms may support more possibilities like AVR controllers supports **INPUT_PULLUP**. Please note **OUTPUT**, **INPUT** and **INPUT_PULLUP** are all in capital letters. By giving direction as **OUTPUT**, chosen pin act as output and similarly for **INPUT**. **INPUT** direction takes floating input as Tri-state while **INPUT_PULLUP** take floating input as **HIGH**. This function has no output.

Digital driver functions accept pin number by three methods/ways : 

a) Universal Morey_os pin numbers which are portable across all controllers or platforms or boards, only limited by selected controller's capability.
Universal Morey_os pin numbers are denoted as : P0 , P1 , P2 , P3, etc. For Arduino Uno P0 is same as pin0, P1 is same as pin1, etc.

b) Architecture specific pin numbers which are portable across all controllers supported by a selected controller architecture or controller family. Like for AVR_MEGA series, pins are named as A0-A7, B0-B7, C0-C7 and so on. For Arduino Uno D0 is same as pin0, D1 is same as pin1, up to D7 is same as pin7. Then B0 is same as pin8, up to B5 is same as Pin13. And finally C0 is same as pinA0 or pin14, up to C5 is same as pinA5 or pin19. 

c) Lastly Board specific pin numbers like pin0, pin1, pin2, etc.

Please note a Board supports all three methods of pin numbering while controller supports only a) and b) pin numbering methods.

### 2. Digital.write(pin,value);

This function is used to set value of an output pin. It takes two inputs : pin number and its value. pin numbering we have already discussed before. A digital output pin can be given three possible values a) LOW or 0 b) HIGH or 1 c) TOGGLE or 2. LOW sets output low, HIGH sets output high, while TOGGLE toggles the output. Please note **LOW** , **HIGH** and **TOGGLE** are all in capital letters. This function has no output. **This function should not be used for pins which are set as INPUT or INPUT_PULLUP by Digital.pinmode function.**

### Digital.read(pin);

This function is used to read the input status of an input pin. It takes one input as pin number and gives 1 or 0 as output. This function can also be used for pins which are set in OUTPUT direction. This function can read the current output state of the selected pin.


