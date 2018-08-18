
## These instructions should work on Ubuntu 16.04, 16.10, and 17.04.

### For Ubunutu 18.04 add bionic universe before updating the available packages list

```bash
sudo add-apt-repository "deb http://archive.ubuntu.com/ubuntu bionic universe"
```

### Update the list of available packages and install available upgrades

```bash
sudo apt-get update
sudo apt-get upgrade
```

### Install GNU Radio

GNU Radio may be installed by manually compiling from source, [the PyBOMBS](https://github.com/gnuradio/pybombs) GNU Radio install management system, or using APT to install from the Ubuntu package repository.

Using the Ubuntu package repository and the APT package manager is the currently preferred method for [installing GNU Radio](http://gnuradio.org/redmine/projects/gnuradio/wiki/InstallingGR): 
 
```bash
sudo apt-get install gnuradio-dev gr-osmosdr libhackrf-dev libuhd-dev
```

### Install tools to compile Trunk Recorder
```bash
sudo apt-get install git cmake build-essential libboost-all-dev libusb-1.0-0.dev libssl-dev
```

### Proceed to [building Trunk Recorder](https://github.com/robotastic/trunk-recorder/wiki/Building-Trunk-Recorder).