##Transmitter Node

###Protocol

I created a transmission protocol that looks like:

| 'x' | '/' | doorStateData | '/' | 'x' |
   0     1          2          3     4

The char array of data is transmitted to the receiver node.

***

##Receiver Node

###Receiver

I modified a method that I have made for another project to process the protocol that I have created to transmit the door state data in this project.

###Micro SD card

I inserted the information about the door state into a text file in the SD card in a way that it is useful to users.