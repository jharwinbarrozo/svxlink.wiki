This is a quick instruction on how to install svxlink from source code. An easier way is to use precompiled packages already available in the latest Raspbian release.

### Configure some Raspberry stuff (optional)
  `sudo raspi-config`

### Load packages (verified for Raspbian Buster 2020-02-05)
  `sudo apt update`   
  `sudo apt install g++ cmake make libsigc++-2.0-dev libgsm1-dev libpopt-dev tcl-dev libgcrypt20-dev libspeex-dev libasound2-dev libopus-dev librtlsdr-dev doxygen groff alsa-utils vorbis-tools curl libcurl4-openssl-dev git rtl-sdr libcurl4-openssl-dev cmake libjsoncpp-dev`
  
### Create svxlink group, this is to prevent error during make install when svxlink group don't exist
  `sudo useradd -r -g daemon svxlink`

### Create svxlink user and add to groups
  `sudo useradd -rG audio,plugdev,gpio,dialout svxlink`

### Download the software from Github and compile
  `git clone http://github.com/sm0svx/svxlink.git`   
  `mkdir svxlink/src/build`   
  `cd svxlink/src/build`   

  `cmake -DUSE_QT=OFF -DCMAKE_INSTALL_PREFIX=/usr -DSYSCONF_INSTALL_DIR=/etc -DLOCAL_STATE_DIR=/var -DWITH_SYSTEMD=ON ..`   
  
  `make -j4`   
  `make doc`   
  `sudo make install`   
  if there's any error like /bin/chown: invalid group: 'svxlink:svxlink'   
  `sudo addgroup --gid 496 svxlink`   
  `sudo ldconfig`   

### Download Sounds
English:

  `cd /usr/share/svxlink/sounds/`   
  `sudo curl -LO https://github.com/sm0svx/svxlink-sounds-en_US-heather/releases/download/18.03.1/svxlink-sounds-en_US-heather-16k-18.03.1.tar.bz2`   
  `sudo tar xvjf svxlink-sounds-en_US-heather-16k-18.03.1.tar.bz2`   
  `sudo ln -s en_US-heather-16k en_US`   

### Start SvxLink now and always after reboot
  `sudo systemctl enable --now svxlink`   

### To set certain sound card to be always on default, first run   

`$ alsamixeredit`   
// Press F6 to know what is the number of your preferred sound card,
take note of that number (usually 0 1 2 3)   

//Then edit alsa.conf   
`$ sudo nano /usr/share/alsa/alsa.conf`   

`defaults.ctl.card 0`   
`defaults.pcm.card 0`

Change both to 1 (if your preferred soundcard has number 1 indicated from alsamixer)   

### hidraw permission
   `sudo nano /etc/udev/rules.d/99-com.rules`   
   `SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0d8c", GROUP="audio", MODE="0660"`   

### To run svxlink
   `svxlink`

### Start and stop Svxlink
  `sudo systemctl start svxlink`   
  `sudo systemctl stop svxlink`   

### Monitor logfile
  `tail -f /var/log/svxlink`   

### converting wav to svxlink friendly wav format (16k sampling rate, 16 bit signed integer)
   `sox -r 16000 -b 16 -e signed-integer dv2jb-greeting.wav greeting.wav`

### know the current commit   
   `git log -1`
