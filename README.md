SPDX-License-Identifier: CC-BY-NC-4.0

# Steven-ZYC-Thinkpad_X1_Carbon_gen7_ubuntu24_config
© 2025 Steven Zhang. This work is licensed under a Creative Commons Attribution-NonCommercial 4.0 International License

reference: [Arch linux wiki
](https://wiki.archlinux.org/title/Lenovo_ThinkPad_X1_Carbon_(Gen_7))

# A. Initial setup and install 

## Suppose you install the ubuntu 24.04 LTS without internet connection; **if not, jump to section B**

```
sudo apt update && sudo apt upgrade -y
sudo reboot
```

# B. Firmware update
On **Ubuntu 24.04 LTS** you can install `fwupd` (the Linux firmware updater that works with ThinkPad firmware via LVFS) directly from the official repositories. For more info, plz see [Arch linux wiki](https://wiki.archlinux.org/title/Fwupd)

## 1. Install `fwupd`
`sudo apt install fwupd -y`
This will install the daemon and the CLI tool `fwupdmgr`.

## 2. Enable the LVFS remote

LVFS (Linux Vendor Firmware Service) hosts Lenovo firmware updates.
`sudo apt install fwupd -y`

## 4. Refresh metadata
`sudo fwupdmgr refresh --force`

## 5. Check & Update
Please be noted that especially for this type of ThinkPad, you need to plug-in the battery to have correct check result. 
Or you will see :
> Problems: Device requires AC power to be connected

And insure your ThinkPad **enabled Secure Boot. **
> To enable Secure Boot, reboot your ThinkPad and press Enter when the Lenovo logo can be seen, and you can enter the BIOS. Then go Setup -> Secure Boot

`sudo fwupdmgr get-devices`

To list updates available for any devices on the system:

`sudo fwupdmgr get-updates`

To install updates:

`sudo fwupdmgr update`

# C. Essential libraries
(optional if u have better choice)
After reboot, run `sudo apt autoremove`

`sudo apt install vim curl build-essential cmake git tldr -y` 

# D. Configure the IR camera for face detection
There are two thing you need to consider, one is the hardware driver for IR emitter and the other is the detection and authentication software

## 1. IR emitter
We use `chicony-ir-toggle` to control the IR emitter LED (hardware)
```
# Clone the working repo
git clone https://github.com/PetePriority/chicony-ir-toggle.git

cd ~/chicony-ir-toggle

#Buld the package
mkdir -p build && cd build
cmake ..
make
sudo make install
```
And then you can use v4l2-ctl to test the emitter
```
sudo apt install v4l-utils

v4l2-ctl --list-devices
```
Expected output:
Integrated Camera: Integrated C (usb-xxxx:xx:xx.x-x)
	/dev/video0
	/dev/video1
	/dev/video2
	/dev/video3
	/dev/media0
	/dev/media1

And from my experience the /dev/video2 is the IR cam, but you can test with
```
for d in /dev/video0 /dev/video1 /dev/video2 /dev/video3; do
  echo "Testing $d"
  sudo chicony-ir-toggle -d "$d" on
  sleep 2
  sudo chicony-ir-toggle -d "$d" off
done
```
Automatic configure 
```
sudo linux-enable-ir-emitter -d "/dev/video2" configure
``` 


## 2.  Facial authentication 
We use `howdy` for facial authentication (software, PAM integration)
### Add howdy to your software source

```
sudo add-apt-repository ppa:boltgolt/howdy
sudo apt update
```
### Create a dedicated venv for Howdy
```
# deps needed to build dlib

sudo apt install -y  python3-venv python3-dev libopenblas-dev liblapack-dev libx11-dev

# make a system-wide venv just for howdy
sudo python3 -m venv /opt/howdy-venv
sudo /opt/howdy-venv/bin/pip install --upgrade pip

# install what we need inside the venv (no system break)
sudo /opt/howdy-venv/bin/pip install numpy opencv-python dlib
```
Quick check
`sudo /opt/howdy-venv/bin/python -c "import numpy, cv2, dlib; print('venv OK')"`

### Tell PAM to add that to `PYTHONPATH`:
`echo 'PYTHONPATH DEFAULT=/opt/howdy-venv/lib/python3.12/site-packages' | sudo tee -a /etc/security/pam_env.conf
`
### Verify root now sees dlib via PAM:
```
# spawn a root shell through PAM and import dlib
sudo -i python3 - <<'PY'
import sys, os
print("PYTHONPATH=", os.environ.get("PYTHONPATH"))
import dlib
print("dlib OK")
PY

```
###  Create the `howdy` launcher
```
# create the /usr/bin/howdy wrapper
sudo tee /usr/bin/howdy >/dev/null <<'EOF'
#!/bin/sh
exec python3 /lib/security/howdy/cli.py "$@"
EOF

# make it executable
sudo chmod +x /usr/bin/howdy
```
Now verify:
```
which howdy
howdy version
```
You should see `/usr/bin/howdy` and a version printout.

### Test camera & enroll a face
```
sudo howdy test
sudo howdy add
```
