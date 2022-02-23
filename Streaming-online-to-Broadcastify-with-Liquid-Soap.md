LiquidSoap can run multiple streams, maintain queues of wav, mp3, m4a etc files; https://www.liquidsoap.info/

(wav is all that is needed so set compressWav: false in TR v>4 as its not needed)

Based off the following guide: [Broadcastify Legacy via Liquidsoap](https://wiki.radioreference.com/index.php/Streaming_with_Trunk_Recorder_and_Liquidsoap#How_do_we_stream_it.3F)

## Install liquidsoap and get the service going. 

The easiest way to do this is with liquidsoap docker image, as docker will then handle boot startup & logging rotation/limits
### Docker-compose method
Create a yaml for docker-compose, with a container for each stream you run, here is an example of a 3 stream config:

```
# chown 10000:10001 /var/lib/liquidsoap (create if doesnt exist, this is the liquidsoap uid:gid inside docker container)
# could not be default location for sockets /var/run/liquisoap as it is not persistent so ownership changes are lost
# also add '/var/lib/liquidsoap:/var/lib/liquidsoap' volume to your trunk recorder docker config, for them to share
version: '3.3'
services:
    stream0:
        command:
            - /etc/liquidsoap/stream0.liq
        restart: always
        privileged: true        
        logging:
            options: 
                {'max-size':'5m', 'max-file':'5'}
        volumes:
            - '/root/radio/media:/app/media'
            - '/root/radio/streams:/etc/liquidsoap'
            - '/var/lib/liquidsoap:/var/lib/liquidsoap'
        image: 'savonet/liquidsoap:v2.0.3'
        container_name: stream0
    stream1:
        command:
            - /etc/liquidsoap/stream1.liq
        restart: always
        privileged: true        
        logging:
            options: 
                {'max-size':'5m', 'max-file':'5'}
        volumes:
            - '/root/radio/media:/app/media'
            - '/root/radio/streams:/etc/liquidsoap'
            - '/var/lib/liquidsoap:/var/lib/liquidsoap'
        image: 'savonet/liquidsoap:v2.0.3'
        container_name: stream1
    stream2:
        command:
            - /etc/liquidsoap/stream2.liq
        restart: always
        privileged: true        
        logging:
            options: 
                {'max-size':'5m', 'max-file':'5'}
        volumes:
            - '/root/radio/media:/app/media'
            - '/root/radio/streams:/etc/liquidsoap'
            - '/var/lib/liquidsoap:/var/lib/liquidsoap'
        image: 'savonet/liquidsoap:v2.0.3'
        container_name: stream2
```

Note the command section for each stream, this is the liquidsoap config file that is run for each stream config below, and in this case located in /root/radio/streams on the host.

Add '/var/lib/liquidsoap:/var/lib/liquidsoap' volume to your trunk recorder docker config, for them to share.

You must then chown 10000:10001 /var/lib/liquidsoap/ , (create if doesnt exist), this is the liquidsoap uid:gid inside docker container)

To then start (once configs are setup below) use
`docker-compose -f liquidsoap.yaml up`
This will download the docker image, created the container, set it autostart and run it with the terminal attached. ctrl+c will stop the container but it will start automatically on next boot. added `-d` will start it detached to terminal in the background. as well as up, command there is stop, start and down

## Stream config setup

I run multiple streams, so I put the common code in a file called stream.inc and then put the individual settings for each in a .liq file and include stream.inc from each.

Here is my stream.inc
```

# Configure Logging
log.stdout.set(true) #log to console, if running in docker, docker will save to file as well
log.file.set(false) 
log.file.path.set("<syslogdir>/<script>-#{STREAMID}.log")
log.level.set(4)

# create a socket to send commands to this instance of liquidsoap
settings.server.socket.set(true)
settings.server.socket.path.set("/var/lib/liquidsoap/#{STREAMID}.sock")
# chown 10000:10001 /var/lib/liquidsoap (create if doesnt exist, this is the liquidsoap uid:gid inside docker container)
# could not be default location for sockets /var/run/liquisoap as it is not persistent so ownership changes are lost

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

...and then stream0.liq, stream1.liq, stream2.liq, streamX.liq

```
#!/usr/bin/liquidsoap
HOST="audioX.broadcastify.com"
MOUNT="/mountPoint"
PASSWORD="password"
NAME="name-sent"
STREAMID="internal-name"
%include "stream.inc"
```

Change `audioX` under `HOST` to the audio server ID. `audio1`, `audio2`, etc.


## Stream Use

Trunk recorder sound files are queued by using the `uploadScript` setting that is run at the completion of each recording per each system. Here is my python3 script that determines which stream to send a recording to and adds it to the specific liquid soap queue via a socket communication. Your logic for which stream to send it too will be based and your own setup and needs. Mine uses a txt file with one talkgroup id per line called TALKGROUP.list which acts as a whitelist to send those calls to STREAM0 from SYSTEM_NAME, and anything not in that list goes into STREAMID1. And everything from the other system I monitor goes into STREAM2. There is also some logic to determine if to delete the wav file or not, as during testing I keep some recordings for review later. Details about the recording passed to this script, from trunk recorder, are available in the JSON file data at jsonData. These can be used to work out which stream to send it to. 
Meta tags while possible are not used in this example, but maybe one day.

```
#!/usr/bin/python3
#
# for docker trunk recorder user root to run/execute this, set permissions on this file to 744
#
import socket
import sys
import os
import time
import re
import json

filepath = sys.argv[1]
jsonpath = os.path.splitext(filepath)[0] + ".json"
#while tr v4+ does pass json path as arg, will still generate it this way for v3 compat

with open(jsonpath, 'r') as f:
  jsonData = json.load(f)
talkgroup = jsonData['talkgroup']


# Create a UDS socket
sock = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)

# Connect the socket to the port where the server is listening

delete = True
if 'SYSTEM_NAME' in filepath:
    with open('TALKGROUPS.list') as file:
        talkgroups= file.readlines()

    if talkgroup in talkgroups:
        server_address = '/var/lib/liquidsoap/STREAMID0.sock'
        #delete = False
    else:
        server_address = '/var/lib/liquidsoap/STREAMID1.sock'
else:
    server_address = '/var/lib/liquidsoap/STREAMID2.sock'
    #delete = False

print ('connecting to %s' % server_address)

try:
        sock.connect(server_address)
except socket.error as msg:
        print('socket error')
        print(msg)
        sys.exit(1)

try:
    # Send data

    message = 'request.queue_0.push {0}\n\r'.format(filepath) #was queue.push LS < 2
    print('sending "%s"' % message.strip())
    sock.sendall(message.encode())

# useful for debugging by print liquidsoap socket response messages
#    while True:
#        data = sock.recv(16)
#        if (re.search('END', data.decode())):
#           break
#        print(data.decode())

finally:
    print('closing socket')
    match = 0
    quit = "exit\r\n"
    sock.send(quit.encode()) #to avoid disconnect without goodbye message, though not necessary :)
    time.sleep(0.1) #to avoid disconnect without goodbye message, though not necessary :)
    sock.close()
    if delete:
        print('deleting files')
        os.remove(filepath)
        os.remove(jsonpath)

```

Note that once liquid soap is running a config and connected to broadcastify your stream will appear as online, **regardless of whether trunk-recorder is running** and sending anything to liquid soap or not.