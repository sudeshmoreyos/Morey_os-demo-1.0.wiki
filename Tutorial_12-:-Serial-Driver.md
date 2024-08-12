  [Home](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-4-:-Arduino-Uno-as-a-Board-in-Morey_os) [<<Prev](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial_11-:-Seven-Segment-Multiplexing-Library) 12

# Introduction to Serial Driver

In Morey_os, the `Serial.h` driver is designed to facilitate serial communication between your microcontroller and other devices, including computers and peripherals. This driver supports various functions that allow us to configure the serial port, check for incoming data, read data, and send both standard and constant string data over the serial connection.

In order to use this driver we need to include header file :

```
#include "Serial.h"
```

Please note that the alphabet 'S' must should be in uppercase, while all other letters are in lowercase.

## Serial driver supports following functions :

**1. Serial.begin(baud_rate,SERIAL_8N1);**

**2. Serial.available();**

**3. Serial.read();**

**4. Serial.write();**

**5. Serial.print("Output String");**

**6. Serial.println("Output String with new line");**

**7. Serial.constPrint("Output String");**

**8. Serial.constPrintln("Output String with new line");**

**9. Serial.printBytes(data, length);**

# 1. Serial.begin(baud_rate,SERIAL_8N1)

The `Serial.begin()` function initializes the serial communication by setting up the baud rate and configuration. The baud rate defines the speed of communication, typically in bits per second (bps), while SERIAL_8N1 specifies the format of the data being transmitted.

There are 2 parameters which should be passed to the function:

* baud_rate: The speed of communication in bits per second. In Morey_os baud rates include 1200, 4800, 9600, 10000.
* SERIAL_8N1: This is a configuration macro representing 8 data bits, no parity bit, and 1 stop bit.

Example:
```
1. Serial.begin(baud_rate,SERIAL_8N1);
```

# 2. Serial.available()

This function checks that the serial data on serial port is available or not

# 3. Serial.read()

This `Serial.read()` function is used to read the character from the front of the serial. This function can read only one byte of data. This function should be called only when data is available and this function returns the a character. If no data is available then this return -1.

Example:
```
if (Serial.available() > 0) {
    char receivedByte = Serial.read();
    // Process the received byte
}
```

# 4. Serial.print("Output String")

The `Serial.print()` function sends data over the serial port. The data can be a string, character, or number. The function does not append a newline character at the end. this function use Random Access Memory(RAM) for the operation. 


# 5. Serial.println("Output String")

# 6. Serial.constPrint("Output String")

# 7. Serial.constPrintln("Output String")
