# Trunk Recorder

## Setting up [GNU Radio](http://gnuradio.org/) on a fresh [Ubuntu](http://www.ubuntu.com/) Version 16.04 [Release](http://releases.ubuntu.com/16.04/)

There are a few methods to install GNU Radio. Source, [PyBOMBS](https://github.com/gnuradio/pybombs), or Distribution package manager. In this setup we will be using apt-get to install GNURadio (fastest method I have used). GNU Radio Version in apt-get as of 07/11/2016 is 3.7.9.  
Using a package manager is the currently preferred method from the GNU Radio Project, [Installing GNU Radio](http://gnuradio.org/redmine/projects/gnuradio/wiki/InstallingGR).

### Using apt-get to get GNU Radio and other prerequisites for Trunk Recorder
Update currently install packages

`sudo apt-get update`  
`sudo apt-get upgrade`

Install GNU Radio with other prerequisites  
`sudo apt-get install gnuradio gr-osmosdr libhackrf-dev libuhd-dev`  

Install tools to compile Trunk Recorder  
`sudo apt-get install git cmake build-essential libboost-all-dev libusb-1.0-0.dev`  

Get source for Trunk Recorder  
Note: I put all my Radio related code into ~/radio/, change this as you wish  

`mkdir ~/radio`  
`cd ~/radio/`  
`git clone https://github.com/robotastic/trunk-recorder.git`  
`cd trunk-recorder`  
`cmake .`  
`make`  

### Running trunk recorder. 
If all goes well you should now have the executable named recorder.  
Once you have a config.json file created and setup for your local system, see [Project README for config.json info](https://github.com/robotastic/trunk-recorder/blob/master/README.md#configure).  
You just need to run  
`./recorder`

## Setting up [GNU Radio](http://gnuradio.org/) on a fresh [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) Jessie Release


### Using apt-get to get GNU Radio and other prerequisites for Trunk Recorder
Update currently install packages

`sudo apt-get update`  
`sudo apt-get upgrade`

Expand the filesystem
`sudo raspi-config`

Install GNU Radio with other prerequisites  
`sudo apt-get install gnuradio gr-osmosdr libhackrf-dev libuhd-dev`  

Install tools to compile Trunk Recorder  
`sudo apt-get install git cmake build-essential libboost-all-dev libusb-1.0-0.dev libcppunit-dev liblog4cpp5-dev libssl-dev`  

Get source for Trunk Recorder  
Note: I put all my Radio related code into ~/radio/, change this as you wish  

`mkdir ~/radio`  
`cd ~/radio/`  
`git clone https://github.com/robotastic/trunk-recorder.git`  
`cd trunk-recorder`  
`cmake .`  
`make`  

### squelch_base_cc.h
You may need to copy squelch_base_cc.h into the include directory. The older version of apt-get left this file out. Copy it from another install.

### Running trunk recorder. 
If all goes well you should now have the executable named recorder.  
Once you have a config.json file created and setup for your local system, see [Project README for config.json info](https://github.com/robotastic/trunk-recorder/blob/master/README.md#configure).  
You just need to run  
`./recorder`