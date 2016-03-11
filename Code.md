#Code

##Source Code
For this project I used the RFM22 example code provided by SparkFun. A fork of the origingal repository can be found here: [Source Code](https://github.com/dlubawy/RF_Transceiver_Breakout-RFM22B).

##Changes to Source
The first thing I had to do was change the Makefile for my Arduino Uno (ATmega328p) and host system: [Code Diff](https://github.com/dlubawy/ECE387_Chip_Interface/commit/2cc5c761aa45b6e465d35f0b00ecec038a75dbda).

The source code from SparkFun was made for an Arduino Pro (ATmega328) and the pin setup was not right for my Arduino Uno (ATmega328p) so I had to also fix that: [Code Diff](https://github.com/dlubawy/ECE387_Chip_Interface/commit/9d79662519cf3f2a964507144eed92fa706a89b9?diff=unified).

Furthermore, the serial communication was not properly implemented in the source (baudrate not set) and it felt too messy. So I created [uart.c](https://github.com/dlubawy/ECE387_Chip_Interface/blob/master/Firmware/Transmit_Example/uart.c) and [uart.h](https://github.com/dlubawy/ECE387_Chip_Interface/blob/master/Firmware/Transmit_Example/uart.h). This properly setup serial communication with the proper baudrate and made things feel cleaner: [Code Diff](https://github.com/dlubawy/ECE387_Chip_Interface/commit/7d0f95349e4bfb9a4e32b41ae01d8efab9196e13).

The final major change was adding the temperature sensor's functionality to the code: [Code Diff](https://github.com/dlubawy/ECE387_Chip_Interface/commit/d45935b1d8006947a456fd26c324f0520543b1b2).

The rest of the changes was mostly code refactoring, but overall from 2/4/2016 - 3/11/2016, I made 721 additions and 4,593 deletions to the original source code: [Commits Graph](https://github.com/dlubawy/ECE387_Chip_Interface/graphs/contributors?from=2016-02-04&to=2016-03-11&type=c).