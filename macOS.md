
## These instructions should work on OS X 10.10, OS X 10.11, and macOS 10.12.

### Install MacPorts 

Follow [the instructions from the MacPorts project to install the appropriate version of MacPorts](https://www.macports.org/install.php) for your version of macOS.

If you have already installed MacPorts, make sure your ports tree is up to date:
```bash
sudo port selfupdate
```

### Install GNU Radio

The preferred method for [installing GNU Radio](http://gnuradio.org/redmine/projects/gnuradio/wiki/InstallingGR) on macOS is: 
 
```bash
sudo port install gnuradio uhd gr-osmosdr
```

### Install tools to compile Trunk Recorder
```bash
sudo port install cmake boost uhd libusb cppunit
```

### Install tools for OpenMHz
If you are interested in uploading recordings to OpenMHz, install FFMPEG to convert the Wav files to M4a.
```bash
sudo port install ffmpeg +nonfree
```

### Proceed to [building Trunk Recorder](https://github.com/robotastic/trunk-recorder/wiki/Building-Trunk-Recorder).