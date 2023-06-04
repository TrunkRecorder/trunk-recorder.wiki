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
* [Performance considerations](Performance-considerations)

## Running
* [Running Trunk-Recorder](Running-Trunk-Recorder)
* [Monitoring system performance, activity & email alerts](Monitoring-system-performance,-activity-&-email-alerts)
* [statusServer web sockets python example](https://github.com/robotastic/trunk-recorder/wiki/statusServer-web-sockets-python-example)
* [[Script to monitor for 0 digitalRecorders available]]

## Playback & Sharing
By default, Trunk Recorder records and dumps recorded audio files into a directory of your choosing (along with a JSON file if configured to do so). Here are a couple of options to make it easier to browse through recordings (and share them on the Internet).

* [[Uploading-to-OpenMHz]]
* [Streaming online to Broadcastify with Liquid Soap](Streaming-online-to-Broadcastify-with-Liquid-Soap)
* [Broadcastify Calls (API)](https://forums.radioreference.com/threads/405236/)-[Wiki](https://wiki.radioreference.com/index.php/Broadcastify-Calls-Trunk-Recorder)
* [Trunk Player](https://github.com/ScanOC/trunk-player) - A great Python-based server. Requires knowledge of Python and nginx.
* Jason McHuff's (@rosecitytransit) [audioplayer.php Web page](Using-audioplayer.php) 
  * Daily log and "live" version at [rosecitytransit/trunk-recorder-daily-log](https://github.com/rosecitytransit/trunk-recorder-daily-log)
* [Rdio Scanner](https://github.com/chuot/rdio-scanner), provides a good looking, scanner style interface for listening to Trunk-Recorder.

## Trunk Recorder Plugins
Trunk Recorder 4.0 introduced an API to allow users to build plugins to develop custom upload workflows or reporting mechanisms. Development notes for this [API](https://github.com/robotastic/trunk-recorder/blob/master/trunk-recorder/plugin_manager/plugin_api.h) can be found [here](https://github.com/robotastic/trunk-recorder/blob/master/docs/notes/PLUGIN-SYSTEM.md).  Some available plugins are listed below:
| Name | Description |
| ---- | ----------- |
| [trunk-recorder-mqtt-status](https://github.com/robotastic/trunk-recorder-mqtt-status) | Trunk Recorder status over MQTT.|
| [trunk-recorder-mqtt-status](https://github.com/taclane/trunk-recorder-mqtt-status) (community fork) | Trunk Recorder status and unit updates over MQTT.|
| [trunk-recorder-mqtt-statistics](https://github.com/robotastic/trunk-recorder-mqtt-statistics) | Trunk Recorder call info over MQTT.|
| [trunk-recorder-daily-log](https://github.com/rosecitytransit/trunk-recorder-daily-log) | Daily call log and live Web page|
| [trunk-recorder-decode-rates](https://github.com/rosecitytransit/trunk-recorder-decode-rates) | Control channel decode rates logger and PHP SVG graph|

## Community Resources
Trunk-recorder can be extended through the use of scripts and plugins.  Some examples can be found [here](https://github.com/robotastic/trunk-recorder/wiki/Community-Scripts-and-Resources).

___
* [[FAQ]]