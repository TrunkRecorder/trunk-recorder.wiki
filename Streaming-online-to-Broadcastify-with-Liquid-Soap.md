Liquid soap can run multiple streams, maintaining queues of wav or mp3 file and much more https://www.liquidsoap.info/

Based off following guide: [Broadcastify Legacy via Liquidsoap](https://wiki.radioreference.com/index.php/Streaming_with_Trunk_Recorder_and_Liquidsoap#How_do_we_stream_it.3F)

Install liquidsoap and get the service going.

Note: In debian >= 10.0 a init startup script does not seems to be included by default. Liquid soap provides a script to set this up, but i didnt have great luck with it instead resorting to getting the old Debian 9 /etc/init.d/ script and using that. https://github.com/savonet/liquidsoap-daemon/

Once running it will look for .liq files in /etc/liquidsoap as to what it should do on startup. You can either put your config files there, or symlink them there, or symlink /etc/liquidsoad to somewhere else where you keep your scripts.

The link at the top of the page has several versions, that for me are too complicated and I didnt need meta tags.

I run multiple streams, so I put the common code in a file called stream.inc and then put the individual settings for each in a .liq file and include stream.inc from each.

Here is my stream.inc
```
set("tag.encodings",["UTF-8","ISO-8859-1"])

# Configure Logging
set("log.file",false)
set("log.level",3)# 5 debuc
set("log.stdout",false)
set("log.syslog",true)
set("log.syslog.facility","DAEMON")
set("log.syslog.program","liquidsoap-#{STREAMID}")

# create a socket to send commands to this instance of liquidsoap
set("server.socket",true)
set("server.socket.path","<sysrundir>/#{STREAMID}.sock")
set("server.socket.permissions",511)
# This creates a 1 second silence period generated programmatically (no disk reads)
silence = blank(duration=1.)

recorder_queue = request.queue()
recorder_queue = server.insert_metadata(id="S4",recorder_queue)

# If there is anything in the queue, play it.  If not, play the silence defined above repeatedly:
stream = fallback(track_sensitive=false, [recorder_queue, silence])

output.icecast( %mp3(stereo=false, bitrate=16, samplerate=22050),
  host=HOST, port=80, password=PASSWORD, genre="Scanner",
  description="Scanner audio", mount=MOUNT,  name=NAME, user="source", stream)
```
and then stream0.liq
```
#!/usr/bin/liquidsoap
HOST="audioX.broadcastify.com"
MOUNT="/mountPoint"
PASSWORD="password"
NAME="name-sent"
STREAMID="internal-name"
%include "stream.liq"
```