##Known Bugs
OpenR has a few known bugs and improvements that could be made in order to be more effective in tracking door metrics for users.

###Transmission Issues

Because OpenR was tested with a transmitter/receiver displacement of nearly 200 ft, there were often invalid transmissions.  In order to solve this problem, OpenR should be upgraded to support more sophisticated hardware, or applications should require a transmitter/receiver displacement of no more than 100ft.

###Logging

In OpenR's current iteration, logging is effective if the user checks the SD card right after seeing that the receiver node has indicated that the door is open because OpenR doesn't provide the user with a unique time; it only tells the user the time with respect to when the door was opened.  In order to track logged data with more detail, a more involved logging algorithm would be required.  In the future, OpenR could have a logging protocol that includes a time stamp or some way to give the user more information about when the door was accessed without needing a reference time.

##Future Applications of OpenR

In the future, OpenR could be integrated into smart home applications to track door metrics or even track appliances such as refrigerators and dishwashers to optimize utility costs.