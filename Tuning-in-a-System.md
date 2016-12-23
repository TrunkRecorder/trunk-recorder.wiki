##Research

The first step of recording a radio system, is learning about a system. [Radio Reference](http://www.radioreference.com/apps/db/?coid=1) is a great place to do that. Search for you location and then select the system you are trying to record. Take note of the control channels that he system uses.

##Tuning the source

The next step is to try and receive the control channel for the trunk system, using (GQRX)[http://gqrx.dk/]. GQRX visualizes what your SDR is receiving and makes it easy tune things. While, the system you are trying to tune in may have a lot of control channels, it is generally only transmitting on one. Type in the different frequencies to look for the active control channel.

There is a good chance that when you tune to the active control channel, it will actually be a few thousand Hz above or below the frequency you tuned to. This is because the tuners on most SDRs are not super accurate. Click on the transmission to get the frequency that your SDR thinks it is at.

Trunk Recorder needs to know the amount of tuning error for your SDR in order to successfully tune in transmissions. To calculate this, take frequency that the SDR was tuned to, 854.548MHz, and subtract the actual frequency for the channel, 854.5625MHz.

`854.548 - 854.5625 = -0.0145`


