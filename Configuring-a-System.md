## Research

The first step of recording a radio system, is learning about a system. [Radio Reference](http://www.radioreference.com/apps/db/?coid=1) is a great place to do that. Search for you location and then select the system you are trying to record. Take note of the control channels that the system uses.

## Tuning the source

### Frequency

![](images/gqrx.png)

The next step is to try and receive the control channel for the trunk system, using (GQRX)[http://gqrx.dk/]. GQRX visualizes what your SDR is receiving and makes it easy tune things. While, the system you are trying to tune in may have a lot of control channels, it is generally only transmitting on one. Type in the different frequencies to look for the active control channel.

There is a good chance that when you tune to the active control channel, it will actually be a few thousand Hz above or below the frequency you tuned to. This is because the tuners on most SDRs are not super accurate. Click on the transmission to get the frequency that your SDR thinks it is at.

Trunk Recorder needs to know the amount of tuning error for your SDR in order to successfully tune in transmissions. To calculate this, take frequency that the SDR was tuned to, 854.548MHz, and subtract the actual frequency for the channel, 854.5625MHz.

`854.548 - 854.5625 = -0.0145 MHz`

You then have to convert that from MHz to Hz, so multiply you answer by 1,000,000:

`-0.0145 * 1000000 = -14500 Hz`

The amount of tuning error is -14500Hz, so that would go under **error:** for this *source* in the `config.json` file.

### Gain

After you have figured out the amount of tuning error, you now need to find the optimal amount of receiver gain to use. Gain is a measure of how much amplification is used for the received signal, and on some SDRs, there are multiple places along the receive path where a signal can be amplified. If there is not enough gain, the signal will not be strong enough to decode, if there is too much, it can distort the signal and also start amplifying the background RF noise. I generally just mess around with the gain slider in GQRX until the signal looks well defined and their isn't too much noise. If it is impossible to get a well defined signal, that could be a sign that you need a better antenna or should move to a new location. There could also be some strong interference nearby, which can introduce a lot of background noise making it tough to distinguish the signal. USB hubs and USB 3.0 can be notorious for producing RF noise. Once you find the correct gain settings, use them for this source in the `config.json` file.

### Center Frequency
When you set the center frequency for a source, your are picking the frequency that will be in the middle of the block of spectrum that you are recording. Half of the bandwidth for the device will be above that frequency and the other half below. If you are using a HackRF, with 8MHz of bandwidth, and you tune the center frequency to 854MHz, it would cover from 850.0MHz to 858.0MHz. To look find your ideal center frequency, look at what the lowest frequency you want to cover is and what the highest is. The sample rate should be higher that the difference between the low and high frequency. SDRs don't record the best near the edges of the block of spectrum they are recording, so set a slightly higher sample rate than needed. Also, mostly SDRs also mess up the center frequency, so make sure the center frequency doesn't land on a channel you are trying to record.

### Multiple Sources
If the low frequency and high frequency of the system you are trying to capture is greater than the amount of bandwidth your SDR can capture, you need to use multiple SDRs. In addition to being able to use a cheaper SDR, it also helps with performance. When a single SDR is used, each of the Recorders gets fed all of the sampled signal. Each Recorder needs to cut down the multi-megasamples per second into a small 12.5Khz sliver. When you use multiple SDRs, each SDR is capturing only partial slice of the system so the Recorders have to cut down a much smaller amount of sample to get to the sliver they are interested in. This menans that you can have a lot more recorders running!

To use mutliple SDRs, simply define additional Sources in the Source array. The confing-multi-rtl.json.sample has an example of how to do this. In order to tell the different SDRs apart and make sure they get the right error correction value, give them a serial number using the `rtl_eeprom -s` command and then specifying that number in the device setting for that Source, `rtl=2`.

Here is an example of source section for the HackRF I was tuning:
````json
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

