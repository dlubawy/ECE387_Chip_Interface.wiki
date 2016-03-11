#How To Use
##Download
To download the code, you need to have git installed. Then use: `git clone https://github.com/dlubawy/ECE387_Chip_Interface.git`

##Compile and Run
Ensure you have make, gcc, avr-gcc, and avrdude installed. Also, in it's current form this only works for Arduino Uno, but it can work with others with some minor changes.

Change directory to the code: `cd ECE387_Chip_Interface/Firmware/Transmit_Example`.

Use an editor to change the Makefile for your library locations and com port.

Then compile using: `make`

To program the board use: `make program`

##Editing the code
The main aspects of the code are located in main.c. There you can edit the transmit code to fit certain applications.