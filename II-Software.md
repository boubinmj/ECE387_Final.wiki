##Transmitter Node

The flow chart in the figure below is a high level description of the logic that drives the Transmitter Node

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/Flow_Tran.PNG)

###Transmission

The RF transmitter module uses the VirtualWire class to transmit one char array of type char* each second.  The door state is stored in the msg variable and formatted with a protocol that is specific to OpenR.  

The code that utilizes the Virtual Wire Class to transmit the data can be seen in the figure below.

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/Transmission.PNG)

###Data Formatting

The data being transmitted from the transmitter is simple.  If the door is open, '1' is transmitted.  If the door is closed, '0' is transmitted.  The char* message is formatted with a header and footer.  This matches a receiver method that I have already written for another program, and it was easier to format the transmission in this way.

Msg when open:   | 'x' | '/' | '1' | '/' | 'x' |
Msg when closed: | 'x' | '/' | '0' | '/' | 'x' |

The code that formats the method can be viewed below.

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/messageFormat.PNG)
***

##Receiver Node

The Flow Chart in the figure below is a high level description of a the logic that drives the receiver node.

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/Flow_R.PNG)
###Received Message

Below the decode() method can be seen.  This method decodes the message that has been received by the RF receiver on the receiver node.  The receiver takes in the data in the form:

| 'x' | '/' | open/closed | '/' | 'x' |

The decode method parses through the data which is deliver as a char*.  It uses the strtok method with '/' as the deliminator to separate each char of sensor data from the other.  The loop seen below stores each parsed char* into a cell of a char** so that each char* is stored independently.  Then the method uses the atoi function to cast the char values to their integer values (not ASCII).  The integers are then stored into global variables that do not need to be returned.

The decodeMsg() method can be seen in the two figures below.

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/Decode1.PNG)
![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/decode2.PNG)

###Micro SD Card Logging

The OpenR Node uses the Arduino SD library to write data to a text file that can be viewed by users.  The SD card only logs data to a file when the door is open and OpenR is receiving a valid transmission from the transmitter node.

Data is logged each second when the door is open.  The program records how many seconds the door has been open for and whether or not the number of seconds is deemed a dangerous amount of time for the door to be open.  A method used to record data to the Micro SD card can be seen in the figure below.

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/yellow.PNG)

In the figure below, an example of the text format of the text file recorded onto the Micro SD card can be seen.

![](https://github.com/boubinmj/ECE387_Final/blob/master/Images/sdText.PNG)