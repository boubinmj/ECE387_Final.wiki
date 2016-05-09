##Transmitter Node

The OpenR transmitter node is comprised of an ATMega328p on an Arduino Uno that supports one transmitter module and a simple door switch.  The wiring diagram of the transmitter node is below.

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/Transmitter.png)

###Arduino Uno

The Arduino Uno is one of Arduino's most standard microcontrollers.  It is used by many for board prototyping.  It uses the ATMega 328p as it's processor and it has 64Kb of memory.

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/uno.jpg)

###Transmitter

Transmitter Name: Sparkfun RF Link Transmitter 434MHz

In this particular application, the transmitter is powered by a 9V batter to achieve maximum signal strength.  For this installation of OpenR, the signal needs to propagate nearly 200ft.  The transmitter is rated to send accurate transmission for up to 500ft in good weather conditions if it is powered by a 12V power source.

[Source Page](http://www.kr4.us/rf-link-transmitter-434mhz.html?gclid=COmem96Py8wCFQ-raQodZMoKcQ)

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/RF_Transmitter.jpg)

###Power

Power Supply: 9V battery

As stated in the transmitter section, 9V power is needed to provide the necessary signal strength for this application.  9V power is also convenient to use for this application because the transmitter node sits outside, and it has limited access to an AC wall power outlet.

###Switch

Switch Name: Magnetic Door Switch

This simple Door switch is used to determine whether the door is open or closed.  It is connected to the Arduino Uno's 5V power supply at the positive end, and the one Arduino Uno's Digital I/O pin at the input end.  If the switch is closed, the I/O pin will read 5V.  If the switch is open, the I/O pin will read 0V.

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/DoorSwitch.jpg)
***

##Receiver Node

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/Receiver.png)

###Receiver Module

The OpenR receiver is also controlled by an Arduino Uno, and it supports and RF receiver module, a Micro SD Card Module, and 2 LEDs.

The circuit diagram of the Receiver Node can be seen below.

Receiver Name: SparkFun RF Data Link Receiver 434 MHz

In this application, the RF Link Receiver is used to receive transmission from the Transmitter Node from roughly 200ft away.  Unlike the transmitter module, the receiver module is simply powered by the Arduino Uno's onboard power because the operating voltage of the receiver has little effect on the success of the transmission.

[Source Page](https://www.sparkfun.com/products/10532)

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/receiver.jpg)

###Micro SD Card Reader Module

[Source Page](http://www.geeetech.com/wiki/index.php/Arduino_SD_card_Module)

The OpenR Micro SD card module is designed to save the state of the door over time to the SD card so that it can be referenced by OpenR users. 



![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/sd.jpg)