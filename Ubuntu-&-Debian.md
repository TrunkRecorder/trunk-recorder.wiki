These instructions should work on Ubuntu 16.x to 17.x, including Debian 9 and 10.

### For _Ubuntu 18.04_ add bionic universe before updating the available packages list

```bash
sudo add-apt-repository "deb http://archive.ubuntu.com/ubuntu bionic universe"
```
Then run an apt update to pull in the new repo: `sudo apt-get update`


### Install GNU Radio and other associated packages...

GNU Radio may be installed by manually compiling from source, [the PyBOMBS](https://github.com/gnuradio/pybombs) GNU Radio install management system, or using APT to install from the APT package repository.

Using the Ubuntu package repository and the APT package manager is the currently preferred method for [installing GNU Radio](http://gnuradio.org/redmine/projects/gnuradio/wiki/InstallingGR): 
 
```bash
sudo apt-get install gnuradio gnuradio-dev libuhd-dev libgnuradio-uhd3.7.13
```

For all SDR based devices...
```bash
sudo apt install gr-osmosdr libosmosdr0
```

If using HackRF or one of its derivatives...
```bash
sudo apt install hackrf libhackrf0 libhackrf-dev
```

### Install tools to compile Trunk Recorder
```bash
sudo apt-get install git cmake make build-essential libboost-all-dev libusb-1.0-0.dev 
```

### Install dependencies for Trunk Recorder
```bash
sudo apt install ffmpeg libaacs0 libcppunit-dev libcppunit-1.14-0 libvo-aacenc0 libssl-dev openssl curl libcurl3-gnutls libcurl4
```

### Proceed to [building Trunk Recorder](https://github.com/robotastic/trunk-recorder/wiki/Building-Trunk-Recorder).