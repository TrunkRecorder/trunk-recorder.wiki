LiquidSoap can run multiple streams, maintain queues of *.wav or *.mp3 files; https://www.liquidsoap.info/

Based off the following guide: [Broadcastify Legacy via Liquidsoap](https://wiki.radioreference.com/index.php/Streaming_with_Trunk_Recorder_and_Liquidsoap#How_do_we_stream_it.3F)

## Install liquidsoap and get the service going. 

The easiest way to do this is with liquidsoap docker image, as docker will then handle boot startup & logging rotation/limits
### Docker-compose method
Create a yaml for docker-compose, with a container for each stream you run, here is an example of a 3 stream config:

```
# liquidsoap.yaml
# chown 10000:10001 /var/run/liquidsoap/ (create if doesnt exist, this is the liquidsoap uid:gid inside docker container)
version: '3.3'
services:
    stream0:
        command:
            - /etc/liquidsoap/stream0.liq
        restart: always
        logging:
            options: 
                {'max-size':'5m', 'max-file':'5'}
        volumes:
            - '/root/radio/media:/app/media'
            - '/root/radio/streams:/etc/liquidsoap'
            - '/var/run/liquidsoap:/var/run/liquidsoap'
        image: 'savonet/liquidsoap:v2.0.3'
        container_name: stream0
    stream1:
        command:
            - /etc/liquidsoap/stream1.liq
        restart: always
        logging:
            options: 
                {'max-size':'5m', 'max-file':'5'}
        volumes:
            - '/root/radio/media:/app/media'
            - '/root/radio/streams:/etc/liquidsoap'
            - '/var/run/liquidsoap:/var/run/liquidsoap'
        image: 'savonet/liquidsoap:v2.0.3'
        container_name: stream1
    stream2:
        command:
            - /etc/liquidsoap/stream2.liq
        restart: always
        logging:
            options: 
                {'max-size':'5m', 'max-file':'5'}
        volumes:
            - '/root/radio/media:/app/media'
            - '/root/radio/streams:/etc/liquidsoap'
            - '/var/run/liquidsoap:/var/run/liquidsoap'
        image: 'savonet/liquidsoap:v2.0.3'
        container_name: stream2
```
Note the command section for each stream, this is the liquidsoap config file that is run for each stream config below, and in this case located in /root/radio/streams on the host.

You must then chown 10000:10001 /var/run/liquidsoap/ , (create if doesnt exist), this is the liquidsoap uid:gid inside docker container)


### Old install method
```

This can be accomplished by doing `apt install liquidsoap` - if you run a non-apt flavor of linux, you can search for `liquidsoap` and it'll show up.

* Note: In Debian >= 10.0 a init startup script does not seem to be included by default. Liquid soap provides a script to set this up, but i didn't have great luck with it instead of resorting to getting the old Debian 9 `/etc/init.d/` script and using that. https://github.com/savonet/liquidsoap-daemon/

Once running it will look for `*.liq` files in `/etc/liquidsoap` as to what it should do on startup. You can either put your config files there, or symlink them there, or symlink `/etc/liquidsoap` to somewhere else where you keep your scripts.

```

Note that once liquid soap is running a config and connected to broadcastify your stream will appear as online, **regardless of whether trunk-recorder is running** and sending anything to liquid soap or not.

## Stream Setup

I run multiple streams, so I put the common code in a file called stream.inc and then put the individual settings for each in a .liq file and include stream.inc from each.

Here is my stream.inc
```
set("tag.encodings",["UTF-8","ISO-8859-1"])

# Configure Logging
set("log.stdout",false)
set("log.file",true)
set("log.file.path","<syslogdir>/<script>-#{STREAMID}.log")
set("log.level",3) # 5 debug

# create a socket to send commands to this instance of liquidsoap
set("server.socket",true)
set("server.socket.path","<sysrundir>/#{STREAMID}.sock")
set("server.socket.permissions",511)
silence = blank(duration=1.) # Create a 1 second silence period - can be reduced down to 0.1 if desired - but not recommended. 

recorder_queue = request.queue()
recorder_queue = server.insert_metadata(id="S4",recorder_queue)

# If there is anything in the queue, play it.  If not, play the silence defined above repeatedly:
stream = fallback(track_sensitive=false, [recorder_queue, silence])

output.icecast(%mp3(stereo=false, bitrate=16, samplerate=22050), host=HOST, port=80, password=PASSWORD, genre="Scanner", description="Scanner audio", mount=MOUNT, name=NAME, user="source", stream)
```

...and then stream0.liq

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

Trunk recorder sound files are queued by using the `uploadScript` setting that is run at the completion of each recording per each system. Here is my python3 script that determines which stream to send a recording to and adds it to the specific liquid soap queue via a socket communication. Your logic for which stream to send it too will be based and your own setup and needs. Mine uses a txt file with one talkgroup id per line called TALKGROUP.list which acts as a whitelist to send those calls to STREAM0 from SYSTEM_NAME, and anything not in that list goes into STREAMID1. And everything from the other system I monitor goes into STREAM2. There is also some logic to determine if to delete the wav file or not, as during testing I keep some recordings for review later. Details about the recording passed to this script, from trunk recorder, are available in filepath, or by parsing the associated JSON file at jsonpath (this example does not but the variable is there). These can be used to work out what to do with it and potentially passed onto broadcastify as meta tags if you want.

```python
#!/usr/bin/python3
import socket
import sys
import os
import time
import shutil

filepath = sys.argv[1]
filename = os.path.basename(filepath)
jsonpath = os.path.splitext(filepath)[0] + ".json"
a = filename.split('-')
tg,other= a[0],a[1]


# Create a UDS socket
sock = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)

# Connect the socket to the port where the server is listening

delete = True
if 'SYSTEM_NAME' in filepath:
    with open('TALKGROUPS.list') as file:
        talkgroups= file.readlines()

    if tg in talkgroups:
        server_address = '/var/run/liquidsoap/STREAMID0.sock'
        delete = False
    else:
        server_address = '/var/run/liquidsoap/STREAMID1.sock'
else:
    server_address = '/var/run/liquidsoap/STREAMID2.sock'
    delete = False

print ('connecting to %s' % server_address)

try:
        sock.connect(server_address)
except socket.error as msg:
        print('socket error')
        print(msg)
        sys.exit(1)

try:
    # Send data
    message = 'queue.push {0}\n\r'.format(filepath)
   # print("message: {0}".format(message))
   # print('sending "%s"' % message)
    sock.sendall(message.encode())

    amount_received = 0
    amount_expected = len(message)
    
    data = sock.recv(16)
    amount_received += len(data)
   # print('received "%s"' % data)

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