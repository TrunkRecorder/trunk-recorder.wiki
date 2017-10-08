# Prologue
  * `this` is a command issued to the bash prompt. These can be entered at the console or via an SSH session.
  * <kbd>this</kbd> is a command / combination from the keyboard.
  * `apt` is used instead of `apt-get` for it's much more pleasant presentation to the end user.
  * This is not the "end all, be all" guide, please don't treat it as such. It is written for myself, but shared in hopes that others will find it useful.

# Prerequisites
This page assumes the following.
  - You are using a Raspberry Pi 3, anything else probably can't keep up.
  - You have just downloaded the latest version of [RASPBIAN STRETCH](https://www.raspberrypi.org/downloads/raspbian/).
  - You have already installed it on the SD Card with something like [etcher](https://etcher.io/).
  - You have setup network access to the device by Ethernet or WiFi.
    - Simply plugging in an Ethernet cable will give you network access in most cases.
    - If you only have WiFi network availability.
      - (From the console, aka plugged into a TV with a keyboard attached.)
      - `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`
      - Replace `NETWORKNAME` with your networks SSID.
      - Replace `NETWORKPASSWORD` with your network's password.
      - Save file with <kbd>Ctrl</kbd> + <kbd>x</kbd> and press <kbd>Enter</kbd>.
      - Restart the Pi with `sudo reboot`.
```
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
        ssid="NETWORKNAME"
        psk="NETWORKPASSWORD"
}
```
  - You are at the console or have secured, enabled and established an SSH session to the device.
    - You can secure your device by changing the default password for pi.
      - `sudo raspi-config`
      - Select **1 Change User Password** and press <kbd>Enter</kbd>.
      - You will now be asked to enter a new password for the pi user and press <kbd>Enter</kbd>.
    - Enabled SSH
      - `sudo raspi-config`
      - Select **5 Interfacing Options** and press <kbd>Enter</kbd>.
      - Select **P2 SSH** and press <kbd>Enter</kbd>.
      - Select **Yes** to the question **Would you like the SSH server to be enabled?** and press <kbd>Enter</kbd>.

# Setup
  * This will get updated information for your system.
  * Upgrade to the latest version of already installed components.
  * Then install new components needed for the building and running of trunk-recorder.
```
sudo apt update
sudo apt upgrade
sudo apt -y install gnuradio gnuradio-dev gr-osmosdr libhackrf-dev libuhd-dev git cmake build-essential libboost-all-dev libusb-1.0-0.dev libcppunit-dev liblog4cpp5-dev libssl-dev autoconf automake libass-dev libfreetype6-dev libsdl2-dev libtheora-dev libtool libva-dev libvdpau-dev libvorbis-dev libxcb1-dev libxcb-shm0-dev libxcb-xfixes0-dev pkg-config texinfo wget zlib1g-dev
git clone https://github.com/gnuradio/gnuradio
cp gnuradio/gr-analog/include/gnuradio/analog/squelch_base_cc.h /usr/include/gnuradio/analog/
git clone https://github.com/robotastic/trunk-recorder.git
mkdir ~/ffmpeg_sources
cd ~/ffmpeg_sources
wget -O fdk-aac.tar.gz https://github.com/mstorsjo/fdk-aac/tarball/master
tar xzvf fdk-aac.tar.gz
wget http://ffmpeg.org/releases/ffmpeg-snapshot.tar.bz2
tar xjvf ffmpeg-snapshot.tar.bz2
```
# Build
```
cd ~/ffmpeg_sources/mstorsjo-fdk-aac*
autoreconf -fiv
./configure --prefix="$HOME/ffmpeg_build" --disable-shared
make
make install

cd ~/ffmpeg_sources/ffmpeg
PATH="$HOME/bin:$PATH" PKG_CONFIG_PATH="$HOME/ffmpeg_build/lib/pkgconfig" ./configure --pkg-config-flags="--static" --bindir="$HOME/bin" --enable-gpl --enable-libass --enable-libfdk-aac --enable-nonfree
PATH="$HOME/bin:$PATH" make
sudo make install

cd ~/trunk-recorder 
cmake .
make
```
# Configuration
[Configure the system](https://github.com/robotastic/trunk-recorder#configure).
# Run
`./recorder`