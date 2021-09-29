# Trunk Recorder

Welcome to the Trunk Recorder Wiki! Please use the sidebar for guided installation and FAQ's.

## Hardware
* [[SDRs]]
* [Embedded SBC (Single Board Computers)](Embedded-SBC-(Single-Board-Computers))

## Installing
* [How to install on different platforms](Installation).
* [[MinimalInstall]] using a Ubuntu Minimal CD.

## Building
* [Compiling/Building Trunk-Recorder](Building-Trunk-Recorder)

## Setup
* [Configuring a System with config.json](Configuring-a-System)

## Running
* [Running Trunk-Recorder](Running-Trunk-Recorder)
* [[Uploading-to-OpenMHz]] _Optional_
* [statusServer web sockets python example](https://github.com/robotastic/trunk-recorder/wiki/statusServer-web-sockets-python-example)

## Playback & Sharing
By default, Trunk Recorder records and dumps recorded audio files into a directory of your choosing (along with a JSON file if configured to do so). Here are a couple of options to make it easier to browse through recordings (and share them on the Internet).

* [OpenMHz](https://openmhz.com/), @robotastic's free hosted platform for sharing recordings.
* [Broadcastify Calls (API)](https://forums.radioreference.com/threads/405236/)-[Wiki](https://wiki.radioreference.com/index.php/Broadcastify-Calls-Trunk-Recorder)
* [[Streaming-online-to-Broadcastify-with-Liquid-Soap]]
* [Broadcastify Legacy via Liquidsoap](https://wiki.radioreference.com/index.php/Streaming_with_Trunk_Recorder_and_Liquidsoap)
* [Trunk Player](https://github.com/ScanOC/trunk-player) - A great Python-based server. Requires knowledge of Python and nginx.
* Jason McHuff's (@rosecitytransit) [audioplayer.php Web page](https://github.com/rosecitytransit/trunk-recorder/blob/master/audioplayer.php) 
  * See v2 and a "live" version at [rosecitytransit/trunk-recorder:kcmscanner](https://github.com/rosecitytransit/trunk-recorder/tree/kcmscanner)
* [Rdio Scanner](https://github.com/chuot/rdio-scanner), provides a good looking, scanner style interface for listening to Trunk-Recorder. Uses Node/NPM.

___
* [[FAQ]]