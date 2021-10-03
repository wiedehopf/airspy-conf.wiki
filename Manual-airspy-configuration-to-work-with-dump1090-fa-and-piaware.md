If you have questions about this guide, you should ask them in this thread:
https://discussions.flightaware.com/t/howto-airspy-mini-and-airspy-r2-piaware-dump1090-fa-configuration/44343

In case your Airspy was purchased earlier than 2017, you will probably need to update its firmware, see the note in regards to ADS-B on the quick start page: https://airspy.com/quickstart/

It's best to use readsb with this guide, in case it isn't yet installed, install it:
https://github.com/wiedehopf/adsb-scripts/wiki/Automatic-installation-for-readsb
```
wget http://flightaware.com/adsb/piaware/files/packages/pool/piaware/p/piaware-support/piaware-repository_3.6.3_all.deb
sudo dpkg -i piaware-repository_3.6.3_all.deb

sudo apt-get update
sudo apt-get install dump1090-fa
```
If you already had dump1090-mutability installed run:
```
sudo apt-get purge dump1090-mutability
```

---

**Use either step 1 a) or option 1 b), not both.**

---
### 1 a) Configuration for users of the piaware sd-card**


```
sudo piaware-config receiver-type relay
sudo piaware-config receiver-host localhost
sudo piaware-config receiver-port 29999
sudo systemctl restart piaware dump1090-fa
```

---
### 1 b) Configuration if you installed piaware/dump1090-fa via apt-get package


```
sudo piaware-config receiver-type rtlsdr
sudo piaware-config receiver-host localhost
sudo piaware-config receiver-port 30005
sudo systemctl restart piaware
```

dump1090-fa configuration in the file `/etc/default/dump1090-fa` needs to be changed, open it via a text editor, for example like this:
```
sudo nano /etc/default/dump1090-fa
```
Either change it to look like the following or just delete everything and paste the following:
```
RECEIVER_OPTIONS="--net-only"
DECODER_OPTIONS="--max-range 360"
NET_OPTIONS="--net --net-heartbeat 60 --net-ro-size 1000 --net-ro-interval 1 --net-ri-port 0 --net-ro-port 30002 --net-sbs-port 30003 --net-bi-port 30004,30104 --net-bo-port 30005"
JSON_OPTIONS="--json-location-accuracy 1"
ENABLED="yes"
```

Compared to the default configuration file the `RECEIVER_OPTIONS` are changed to `"--net-only"`.

Ctrl-x to exit, press y (yes) to save.

To apply the changes to the dump1090-fa config you need to restart it:
```
sudo systemctl restart dump1090-fa
```
---
### 1 c) Other feed clients
If you are using other feed clients set them up as if you had a standard dump1090-fa running.
Use Beast as the protocol and 30005 as port.

---
### 2 Download airspy_adsb

#### a) Raspberry Pi or 32 bit Odroid:

```
cd
mkdir -p airspy
cd airspy
wget -O airspy.tgz https://airspy.com/downloads/airspy_adsb-linux-arm.tgz
tar xzf airspy.tgz
sudo cp airspy_adsb /usr/local/bin/
```

#### b) x86 (Most desktop computers)

```
cd
mkdir -p airspy
cd airspy

# 32 bit
wget -O airspy.tgzhttps://airspy.com/downloads/airspy_adsb-linux-x86.tgz
# 64 bit
wget -O airspy.tgz https://airspy.com/downloads/airspy_adsb-linux-x86_64.tgz

tar xzf airspy.tgz
sudo cp airspy_adsb /usr/local/bin/
```
---
### 3 Automatically starting airspy_adsb per systemd service:

Open /etc/systemd/system/airspy_adsb.service with nano using this command:
```
sudo nano /etc/systemd/system/airspy_adsb.service
```
Copy and paste the following:
```
[Unit]
Description=Airspy ADS-B receiver
Documentation=https://discussions.flightaware.com/t/howto-airspy-mini-piaware-dump1090-fa-configuration/44343/2

[Service]
EnvironmentFile=/etc/default/airspy_adsb
ExecStart=/usr/local/bin/airspy_adsb $OPTIONS $NET $G $GAIN $M $SAMPLE_RATE
Restart=always
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=airspy_adsb
User=root
Group=root
Environment=NODE_ENV=production
Nice=-19

[Install]
WantedBy=multi-user.target
```

Ctrl-X to exit, press Y (yes) to save.

Open /etc/default/airspy_adsb with nano using this command:
```
sudo nano /etc/default/airspy_adsb
```
Paste this and modify it as needed:
```

#gain is 0 to 21, each step of gain is equivalent to about 3dB, so reduce in increments of 1 if 21 is too high
GAIN= 21

#other options, append or remove from the line starting with OPTIONS=
#-f: error correction bits, 0, 1 or 2: default and recommended is 1 for now.
#    (-f 2 is not recommended at the moment when feeding FlightAware and maybe others
#    as they have expressed concern about 2 bit error correction)
#-v: leave it on, will provide messages to system log, read with sudo journalctl -u airspy_adsb
#-x: dx mode, improves reception of weak messages, introduces bogus messages (opinion: not worth it)
#-p: bit packing, reduces USB bandwidth but slightly increases CPU load. Not recommended in most cases.
#-e: preamble filter sensitivity, values: 0.1 to 10.0 (higher values increase CPU load and can improve detection)
#-w <whitelist_threshold>   Whitelist threshold: 1..10 (default: 3, lower not recommended due to bogus messages)
#-b: enable bias-t (50 mA max according to specification, using it to power the rtl-sdr LNA is not recommended as the unit will run too hot)

OPTIONS= -v -f 1

# please always check the following command for the options used by the current version:
# airspy_adsb -h

# sample rate can be 12 or 20, 20 may not work depending on the system
# when using the Airspy Mini a sample rate of 20 MSPS is not officially supported and an extra heat sink attached to the metal case or active ventilation are recommended
SAMPLE_RATE= 12

# when using a sample rate of 20, check if MLAT is stable!
# If MLAT isn't stable, 12 is the better choice and performance is similar in most cases.

#network settings
NET= -l 47787:beast -c localhost:30004:beast

#don't change:
G=-g
M=-m
```

**If you are using the piaware sd-card image, remove `-c localhost:30004:beast` in the last line of the configuration.**

Enabling the bias-t: Add `-b` to the OPTIONS= line
You don’t need to change any other options, but it should be clear from the comment how to change them if you like to.

Ctrl-x to exit, press y (yes) to save.

After creating and saving those two files the service needs to be enabled:
```
sudo systemctl daemon-reload
sudo systemctl enable airspy_adsb
sudo reboot
```

Now airspy_adsb should be starting on boot.

----

### 4 Changing airspy_adsb options

You can read up on the airspy_adsb options in it's help text:
```
airspy_adsb -h
```

If you want to change the airspy options edit the option file with the command

```sudo nano /etc/default/airspy_adsb```

Ctrl-x to exit, press y (yes) to save.

Restart airspy_adsb with

```sudo systemctl restart airspy_adsb dump1090-fa```

 ----
### 5 Discussion of airspy_adsb options

(the following commands assume the program (executable) is located in the folder `/usr/local/bin` which it should be if you downloaded it as described in step 2)

Sample command line to start airpsy_adsb:
(for example if you don't use systemd and couldn't use step 3)
```
sudo nice -n -19 -- /usr/local/bin/airspy_adsb -l 29999:beast -c localhost:30104:beast -v -m 12 -f 1 -g 21
```
Add `-b` to enable the bias tee if necessary. (50 mA current draw maximum, the rtl-sdr LNA will lead to extra heat in the airspy, not recommended)
Adjust the gain by changing the number after `-g`.
You don't need to change any other options.

Refer to the programs help to see what the options mean if you are curious:
```
airspy_adsb -h
```

`-m 20` can yield better results than `-m 12` but is not recommended for the Raspberry Pi as the USB can be too slow to handle the amount of data properly. This is not officially supported for the Airspy Mini but can work, extra cooling is recommended though.
(even on the newest Raspberry Pi 3B+ -m20 is not recommended, testing has shown problems with MLAT when the message rate exceeds 1600) (https://discussions.flightaware.com/t/checking-for-lost-packages-from-airspy/44638)


If you have questions or the guide is not working for you please let me know over at the flightaware forum:
https://discussions.flightaware.com/t/howto-airspy-mini-and-airspy-r2-piaware-dump1090-fa-configuration/44343