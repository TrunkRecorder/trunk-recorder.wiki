Based off following guide: [Broadcastify Legacy via Liquidsoap](https://wiki.radioreference.com/index.php/Streaming_with_Trunk_Recorder_and_Liquidsoap#How_do_we_stream_it.3F)

Install liquidsoap and get the service going.
Note: In debian >= 10.0 a init startup script does not seems to be included by default. Liquid soap provides a script to set this up, but i didnt have great luck with it instead resorting to getting the old Debian 9 /etc/init.d/ script and using that. https://github.com/savonet/liquidsoap-daemon/
