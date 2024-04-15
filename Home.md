Welcome to the Wiki regarding my ECE 484 USB chip interfacing project!

This Wiki page will discuss a high level overview of the project itself while the README file in the repository will give a low level overview of everything needed to run the project as well as how to run the project on your own device.

# Project Overview
For my embedded systems course, ECE 484, I was tasked with using a specific chip and interfacing with a microcontroller providing two parts to this project, a software portion and a hardware portion. To interface with the microcontroller of my choice, I must do so using AVR-GCC in C rather than any Integrated Development Environments (IDEs) specific to microcontrollers like the Arduino IDE. I chose the USB, more specifically the SH-U09C USB to TTL Serial Adaptor, to interface with an Arduino Uno R3 microcontroller.

# Hardware
To create the hardware aspect of this circuit, I had to think about two separate parts. The first was a standard LED circuit with a 100 ohm resistor while the second was connecting the USB chip to the Arduino. The USB has 6 pins for connection: GND, VCC, TXD, RXD, RTS, CTS. GND is ground, VCC is for power (5 volts), TXD is the data transmission pin, RXD is the receive data pin, RTS is the request to send pin, and CTS is the clear to send pin. To connect the USB the GND and VCC pins connect to the Arduino GND and VCC pins while the TXD connects to the RX pin and the RXD connects to the TX pin due to inconsistencies with Arduino data transmission and finally the RTS pin connects to the reset pin to reset the board upon transferring data. 
*A low level circuit diagram is present on the README*

# Software
The software for this chip was difficult to figure out as there were no libraries or C code provided with the chip upon its delivery. I was simply given an area to find the desired drivers necessary and that is all. Upon extensive research it become clear that there were no C libraries created for the USB chip to allow it to interface with the Arduino. However, I noticed that if you install and configure the drivers correctly you can detect your USB via the COM port of your device. This will allow you to interface with your microcontroller to transfer data back and fourth between your device and the microcontroller. 
*The low level guide to installing all necessary softwares and running the code is in the README*

# Demo
Click this [link](https://youtube.com/shorts/3-exS6YY4Po) to watch a youtube demonstration of my circuit blinking an LED after code is uploaded via the SH-U09C USB to TTL Serial Adapter
  

