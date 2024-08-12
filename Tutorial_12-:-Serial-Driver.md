  [Home](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-4-:-Arduino-Uno-as-a-Board-in-Morey_os) [<<Prev](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial_11-:-Seven-Segment-Multiplexing-Library) 12

In Morey_os Serial.h is the driver that we are going to learn about. In order to use this driver we need to include header file :

**#include "Serial.h"**

Please note S is capital, while all other letters are in small letters.

Serial driver supports following functions :

**1. Serial.begin(baud_rate,SERIAL_8N1)**

**2. Serial.available()**

**3. Serial.read()**

**4. Serial.print("Output String")**

**5. Serial.println("Output String")**

**6. Serial.constPrint("Output String")**

**7. Serial.constPrintln("Output String")**


# 1. Serial.begin(baud_rate,SERIAL_8N1)

Initializes the serial communication with the specified baud rate and configuration. SERIAL_8N1 is the standard configuration for 8 data bits, no parity bit, and 1 stop bit.

```c
1. Serial.begin(baud_rate,SERIAL_8N1)
```

# 2. Serial.available()

This function checks that the serial data on serial port is available or not
# 3. Serial.read()

# 4. Serial.print("Output String")

# 5. Serial.println("Output String")

# 6. Serial.constPrint("Output String")

# 7. Serial.constPrintln("Output String")
