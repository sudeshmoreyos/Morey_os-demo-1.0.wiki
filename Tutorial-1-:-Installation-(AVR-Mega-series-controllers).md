[Home](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki) **1** [Next >>](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-2-:-Running-simple-LED-Blink-Program)          

Developing application code in **Morey_os** involves three fundamental steps:

1.	Write the code in accordance with the **Morey_os** coding style
2.	Compile the code
3.	Program the controllers/boards

Step 1 will be explained in detail in [Tutorial-3](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-3-:-Understanding-Morey_os-coding-style). In this tutorial, we will focus on the setup and installation required for Step 2 and Step 3. This tutorial specifically covers the installation process for **AVR Mega** series microcontrollers. Since the **Arduino Uno** is based on the **ATmega328P**, the same setup can be used for it as well.

The installation process involves setting up the following utilities:

1.	Install Git Bash for windows
2.	Install the GNU Make utility
3.	Download the AVR GCC Toolchain
4.	Download the AVRDUDE utility to programming AVR controllers
5.	Updating the environment variables
6.	Cloning the Morey_os embedded operating system repository to your system

## 1. Git Bash Installation: 

Download latest **git bash** for windows from here [Git Bash](https://git-scm.com/downloads). Follow the standard steps and complete the installation. Run it by searching in the windows search option. You should see such window when you run **git bash**:

<img width="457" alt="git_bash" src="https://user-images.githubusercontent.com/108395648/194612807-99e2a0e2-3295-4603-b848-0e69e2fd8d9c.png">


***

## 2. GNU make Installation for windows: 

Next step is to install **GNU make** utility. You can download **make-3.81.exe** version for windows from here [GNU Make](https://sourceforge.net/projects/gnuwin32/files/make/3.81/). **PLEASE NOTE DO NOT DOWNLOAD SED-4.2.1-SETUP.EXE**. Select the default installation location as shown below:

<img width="373" alt="gnu_make" src="https://user-images.githubusercontent.com/108395648/194613348-2f2119ef-f50a-4b81-882e-56c3fac85cf0.png">

Follow the standard installation steps.

## 3. AVR toolchain Installation: 

The next step is to install the **AVR toolchain**. You can download the latest toolchain for **AVR 8-bit** controllers from here: [AVR toolchains](https://www.microchip.com/en-us/tools-resources/develop/microchip-studio/gcc-compilers). After downloading, extract the archive. To keep the directory structure simple and avoid long folder names, rename the extracted folder to **"avr8-gnu-toolchain"**.

In some cases, extracting the archive may create additional nested folders, with the actual toolchain files located inside the innermost directory. If this happens, ensure that you rename and use only the innermost folder that directly contains the toolchain files, as illustrated below:

<img width="727" alt="avr-toolchain" src="https://user-images.githubusercontent.com/108395648/194633135-0e111d41-04ef-4715-b033-67c9db5a787d.png">

Copy this **“avr8-gnu-toolchain”** folder to the location **“C:\Program Files”**.

## 4. AVRDUDE Installation:

In this step, we will download **AVRDUDE**. You can find the latest version for Windows here: [AVRDUDE](http://download.savannah.gnu.org/releases/avrdude/). Typically, the downloaded file will have a name similar to **avrdude-X.x-mingw32.zip**, where X.x represents the latest version. Download this file and extract it.

To keep the directory structure simple and avoid long folder names, rename the extracted folder to **"avrdude"**. In some cases, extracting the archive may create additional nested folders, with the actual contents located inside the innermost directory. If this happens, ensure that you rename and use only the innermost folder that directly contains the **AVRDUDE** files, as shown below:

<img width="727" alt="avrdude" src="https://user-images.githubusercontent.com/108395648/194635191-904a02ed-1f8f-45c0-8055-2796a2caf0a5.png">

Copy this **“avrdude”** folder to the location **“C:\Program Files”**.

**AVRDUDE for Atmega4809 series (17-04-2026)** : To program **atmega4809** controller directly from Morey_os, we will need avrdude7 which is not officially launched as on today. Unofficial link for windows build is as follows:

https://www.avrfreaks.net/sfc/servlet.shepherd/document/download/0693l00000VJNlkAAH


## 5. Update Environment Variables: 

Now we need to update the **environment variables** in windows so that we can run **make** utility, **AVR-toolchain** utilities and **avr-dude** from **GIT Bash**. Follow the steps :

a.	On the Windows taskbar, right-click the Windows icon and select System.

<img width="225" alt="environment-1" src="https://user-images.githubusercontent.com/108395648/194635485-4dd4d030-cd58-4ace-a2cf-245ca2cc4f17.png">


b.	In the Settings window, under Related Settings, click Advanced system settings.

![environment-2](https://user-images.githubusercontent.com/108395648/194635617-32c1debe-650f-4f2d-afe1-c081986b1d17.png)


c.	On the Advanced tab, click Environment Variables.

<img width="303" alt="environment-4" src="https://user-images.githubusercontent.com/108395648/194635878-93fe9632-7764-47a4-8809-976610be24e7.png">


d.	Go to “Path” under User variables and click “edit”

<img width="561" alt="environment-5" src="https://user-images.githubusercontent.com/108395648/194635997-d54b63b1-2b84-4e1d-83ab-6b84d13b29a6.png">

e.	Click new and add user variable for make utility as shown below:

<img width="379" alt="environment-make" src="https://user-images.githubusercontent.com/108395648/202399893-d242e82e-049b-41c1-8d2f-280a8ef21db6.png">


f.	Similarly, click new and add user variable for avr toolchain as shown below:

<img width="377" alt="environment-avr-toolchain" src="https://user-images.githubusercontent.com/108395648/202401136-8be08f48-17ef-47e0-a45d-6cf32b4f598f.png">

g.	Again click new and add user variable for avrdude as shown below:

<img width="379" alt="environment-avrdude" src="https://user-images.githubusercontent.com/108395648/202401789-73f94006-8859-4d12-b878-0feb752d4a0a.png">


Press Ok and save the settings.


## 6. Check for successful Installation: 

To check if you have done the installation of **make** utility, **AVR toolchain** and **AVRDude** correctly you may check in **git bash** by typing:

a. **Make utility** 
```
make -v
```
<img width="453" alt="gnu_make-2" src="https://user-images.githubusercontent.com/108395648/194613544-c5a84233-e579-476d-afea-9a84ee6cd611.png">


b.	**Avr toolchain** 
```
avr-gcc --version
```

<img width="447" alt="avr-gcc-test" src="https://user-images.githubusercontent.com/108395648/194636562-b742da15-e87e-4f0f-971c-f6c7f1328b4c.png">


c.	**Avrdude** 
```
avrdude
```

<img width="474" alt="avrdude-test" src="https://user-images.githubusercontent.com/108395648/194636615-24c436c5-1ce4-4d4c-918a-60843a03b702.png">


## 7. Clone **Morey_os**: 

Finally you need to clone the **Morey_os** repository on your system. This can be done by 

a.	Downloading the zip files from here [Morey_os Demo](https://github.com/sudeshmoreyos/Morey_os-demo-1.0) 

or

b.	Running commands in **git bash**

*	Select C drive as current directory:
```
cd /c
```
*	Clone **Morey_os** : 
```
git clone --recursive https://github.com/sudeshmoreyos/Morey_os-demo-1.0
```

<img width="445" alt="morey_os" src="https://user-images.githubusercontent.com/108395648/194637001-8c9d3982-b897-4650-9e74-226a5b0bca2d.png">

**Great!** You are done with **Morey_os** installation process. Now its time to try out your first example in **Morey_os**. So lets proceed to [Tutorial-2](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-2-:-Running-simple-LED-Blink-Program).

[Home](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki) **1** [Next >>](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-2-:-Running-simple-LED-Blink-Program)     
