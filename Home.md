# Trunk Recorder

## Hardware
* [[SDRs]]

## Installing
* [Install via Docker](Docker-Install)
* [Install on Arch Linux](Install-on:-Arch-Linux)
* [Install on Debian or Ubuntu](Ubuntu-&-Debian)
* [Install on MacOS](macOS)
* [Install on a RaspberryPi](Raspberry-Pi-Buster-Install)
* [[MinimalInstall]] using a Ubuntu MinimalCD

## Building
* [Compiling/Building Trunk-Recorder](Building-Trunk-Recorder)

## Setup
* [Configuring a System with config.json](Configuring-a-System)

## Running
* [Running Trunk-Recorder](Running-Trunk-Recorder)
* [[Uploading-to-OpenMHz]] _Optional_

## Playback & Sharing
By default, Trunk Recorder records and dumps recorded audio files into a directory of your choosing (along with a JSON file if configured to do so). Here are a couple of options to make it easier to browse through recordings (and share them on the Internet).

* [OpenMHz](https://openmhz.com/), @robotastic's free hosted platform for sharing recordings.
* [Trunk Player](https://github.com/ScanOC/trunk-player) - A great Python-based server. Requires knowledge of Python and nginx.
* Jason McHuff's (@rosecitytransit) [audioplayer.php Web page](https://github.com/rosecitytransit/trunk-recorder/blob/master/audioplayer.php) 
  * See v2 and a "live" version at [rosecitytransit/trunk-recorder:kcmscanner](https://github.com/rosecitytransit/trunk-recorder/tree/kcmscanner)
* [Rdio Scanner](https://github.com/chuot/rdio-scanner), provides a good looking, scanner style interface for listening to Trunk-Recorder. Uses Node/NPM.

___
* [[FAQ]]