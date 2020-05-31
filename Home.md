# Welcome to the SYS80b SIM PRB wiki!

This software is part of a project for a replacement control board of some pinballs of 80s, namely the _**Gottlieb**_ Pinballs based on the **[System 80/B](http://www.pinwiki.com/wiki/index.php?title=Gottlieb_System_80)** platform ("Sys80b" for short).

The development of easy-to-mount, versatile and cheap pinball replacement boards (PRB), based on modern electronic ICs, has its appeal in the perspective of keeping alive the soul of such fascinating machines. 
**Sys80b “SIM” PRB** would be a nice, cheap replacement of the original Sys80b main board based on SIMulation approach, which offers total behaior customization. The main features of the SIM board should be:

* smaller footprint main board, based on a modern low-cost microprocessor prototypal board and other general purpose electronics
* game-specific code stored on internal board flash memory
* customizable game-specific simulation software, relying on predisposed API
* settings, non-volatile data and log files stored on removable SD card

The hardware prototyping card choosen for the project was the tiny but powerful, Arduino compatible, **[Teensy 4.0](https://www.pjrc.com/store/teensy40.html)**,  with an ARM Cortex-M7 CPU @ 600 Mhz. It operates at 3.3 Volt and requires level-shifting circuitry to connect with 5V Sys80b interface. You can find the PCB board design [here](https://easyeda.com/fabvolpi/sys80b-sim-prb-rev2).

The software for Teensy 4.0 board has been written in **C++** language within MS **Visual Studio** environment with **[Visual Micro](https://www.visualmicro.com/)** extension which lays itself on **[Arduino IDE](https://www.arduino.cc/en/Main/Software)** in integrated by **[Teensyduino](https://www.pjrc.com/teensy/teensyduino.html)** software libraries.

The code may seem quite over-spreaded in many modules. That layout is due to my following intents:
- separate as more as possible generic Pinball entities from specific objects related to the particular Pinball system and specific game, taking advantage of C++ Language inheritance feature
- Separate low-level objects from higher-level ones, i.e. "lamps" from "lights" from higher level "lightgroups" / "lightsets" objects
- build a collection of simple and readable classes as possible
- create possibly reusable software modules in the view of future developement of other Pinball-systems replacement PCB (beyond Sys80b)