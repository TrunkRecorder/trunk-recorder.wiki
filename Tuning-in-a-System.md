##Research

The first step of recording a radio system, is learning about a system. [Radio Reference](http://www.radioreference.com/apps/db/?coid=1) is a great place to do that. Search for you location and then select the system you are trying to record. Take note of the control channels that he system uses.

##Tuning the source

###Frequency

![](images/gqrx.png)

The next step is to try and receive the control channel for the trunk system, using (GQRX)[http://gqrx.dk/]. GQRX visualizes what your SDR is receiving and makes it easy tune things. While, the system you are trying to tune in may have a lot of control channels, it is generally only transmitting on one. Type in the different frequencies to look for the active control channel.

There is a good chance that when you tune to the active control channel, it will actually be a few thousand Hz above or below the frequency you tuned to. This is because the tuners on most SDRs are not super accurate. Click on the transmission to get the frequency that your SDR thinks it is at.

Trunk Recorder needs to know the amount of tuning error for your SDR in order to successfully tune in transmissions. To calculate this, take frequency that the SDR was tuned to, 854.548MHz, and subtract the actual frequency for the channel, 854.5625MHz.

`854.548 - 854.5625 = -0.0145 MHz`

You then have to convert that from MHz to Hz, so multiply you answer by 1,000,000:

`-0.0145 * 1000000 = -14500 Hz`

The amount of tuning error is -14500Hz, so that would go under **error:** for this *source* in the `config.json` file.

###Gain

After you have figured out the amount of tuning error, you now need to find the optimal amount of receiver gain to use. Gain is a measure of how much amplification is used for the received signal, and on some SDRs, there are multiple places along the receive path where a signal can be amplified. If there is not enough gain, the signal will not be strong enough to decode, if there is too much, it can distort the signal and also start amplifying the background RF noise. I generally just mess around with the gain slider in GQRX until the signal looks well defined and their isn't too much noise. If it is impossible to get a well defined signal, that could be a sign that you need a better antenna or should move to a new location. There could also be some strong interference nearby, which can introduce a lot of background noise making it tough to distinguish the signal. USB hubs and USB 3.0 can be notorious for producing RF noise. Once you find the correct gain settings, use them for this source in the `config.json` file.

Here is an example of source section for the HackRF I was tuning:
````
"sources": [
{           "center": 854000000.0,
            "rate": 8000000.0,
            "error": -14500,
            "gain": 14,
            "ifGain": 24,
            "bbGain": 32,
            "digitalRecorders": 4,
            "analogRecorders": 4,
            "fskGain": 0.70,
            "modulation": "fsk4",
            "driver": "osmosdr"
    }
]
````

