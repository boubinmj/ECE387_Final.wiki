##Transmitter Node

###Transmission

The RF transmitter module uses the VirtualWire class to transmit one char array of type char* each second.  The door state is stored in the msg variable and formatted with a protocol that is specific to OpenR.  

The code that utilizes the Virtual Wire Class to transmit the data can be seen in the figure below.

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/Transmission.jpg)

###Data Formatting

The data being transmitted from the transmitter is simple.  If the door is open, '1' is transmitted.  If the door is closed, '0' is transmitted.  The char* message is formatted with a header and footer.  This matches a receiver method that I have already written for another program, and it was easier to format the transmission in this way.

Msg when open:   | 'x' | '/' | '1' | '/' | 'x' |
Msg when closed: | 'x' | '/' | '0' | '/' | 'x' |

The code that formats the method can be viewed below.

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/messageFormat.png)
***

##Receiver Node