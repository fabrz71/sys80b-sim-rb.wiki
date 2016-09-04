# Welcome to the SYS80b SIM PRB wiki!

This software is part of a project for a replacement control board of some pinballs of 80s, namely the _**Gottlieb**_ Pinballs based on the **[System 80/B](http://www.pinwiki.com/wiki/index.php?title=Gottlieb_System_80)** platform ("Sys80b" for short).

The development of easy-to-mount, versatile and cheap pinball replacement boards (PRB), based on modern electronic ICs, has its appeal in the perspective of keeping alive the soul of such fascinating machines. 
**Sys80b “SIM” PRB** would be a nice, cheap replacement of the original Sys80b main board based on SIMulation approach. The main features of the SIM board should be:

* smaller footprint main board, based on a modern low-cost microprocessor prototypal board and other general purpose electronics
* game-specific code stored on internal board flash memory
* customizable game-specific simulation software, relying on predisposed API
* settings, non-volatile data and log files stored on removable SD card

The hardware prototyping card choosen for the project was the tiny but powerful, Arduino compatible, **[Teensy 3.1](https://www.pjrc.com/teensy/teensy31.html)**,  with an ARM Cortex-M4 CPU @ 72 Mhz. Despite the power similar of that of Arduino Due, the board has much less I/O lines than the Arduino Due. Like the Due, the Teensy board works at 3.3 Volt but is 5 Volt tolerant on its inputs. You can find the PCB board desing [here](https://easyeda.com/fabvolpi/Sys80b_SIM_PRB-v82kewO60).

The software for Teensy 3.x board has been written with **[Arduino IDE](https://www.arduino.cc/en/Main/Software)** in **C/C++ language** and is composed by several modules of different abstraction level and for specific functions.

Modules are linked together as “header” files (with “.h” extension) which are called by the main C source file named sys80_prb.c . This is the only way I found at first to approach project complexity, creating several specific source files that are not simple header files but modules containing complete variables and functions definitions and c++ object classes.