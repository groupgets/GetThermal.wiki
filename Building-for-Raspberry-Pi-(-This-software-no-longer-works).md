Important Note
============
GroupGets does not provide coding, firmware, or software support of any kind and will not respond to related requests. All software and firmware provided by GroupGets are offered solely as examples or potential starting points. These repositories may be outdated and are not guaranteed to function as intended.

We do not accept returns or offer replacements due to issues related to software, firmware, or code compatibility.

The software is provided "AS IS", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.


These instructions detail how to build GetThermal for Raspberry Pi, presuming you're starting out from Raspbian Stretch (the current release). If you're starting out with Raspbian Jessie, first upgrade to Stretch, or see the end of this guide for instructions to upgrade.

## 1. Enable OpenGL Kernel driver

In order to experience acceptable rendering performance (both with and without X) you will have to enable the OpenGL driver. Open a terminal and run the following:

```
sudo raspi-config
    Select "Advanced Options"
    Select "GL Driver"
    Select "GL (Full KMS) OpenGL desktop driver with full KMS"
    Select "ok"
    Select "Finish"
sudo reboot
```

## 2. Install development packages

Open a terminal and install the following packages, required for building GetThermal:

```
sudo apt-get install qt5-default qtmultimedia5-dev qtdeclarative5-dev \
    qml-module-qtquick-controls2 qml-module-qtmultimedia \
    qml-module-qtquick-layouts qml-module-qtquick-window2 \
    qml-module-qtquick-templates2 qml-module-qtgraphicaleffects \
    libusb-1.0-0-dev cmake git
```

## 3. Clone and build GetThermal

1. Clone
```
git clone https://github.com/groupgets/GetThermal.git
cd GetThermal
git submodule update --init
```
2. Build libuvc
```
cd libuvc
mkdir build
cd build
cmake ..
make
cd ../..
```
3. Build getthermal
```
mkdir build
cd build
qmake ..
make
```

Congratulations! Your output binary can be found in `release/GetThermal`. You can copy GetThermal to `/usr/bin/` for convenience.

You may find that you lack the permissions to use your PT1 as a normal user. The following command creates a UDEV rule to allow everyone access to the camera:
```
sudo sh -c "echo 'SUBSYSTEMS==\"usb\", ATTRS{idVendor}==\"1e4e\", ATTRS{idProduct}==\"0100\", SYMLINK+=\"pt1\", GROUP=\"usb\", MODE=\"666\"' > /etc/udev/rules.d/99-pt1.rules"
```

The best way to run the application fullscreen is to use the eglfs QPA plugin:
```
GetThermal -platform eglfs
```

### How to install GetThermal on a Raspberry Pi [Video]

[![How to install GetThermal on a Raspberry Pi](https://groupgets-files.s3.amazonaws.com/getthermal/getthermal_video_cover-github.jpg)](https://www.youtube.com/watch?v=l4jXR7OZIUM)

***

# Appendix

## Upgrade Raspbian Jessie to Raspbian Stretch

This is only required if you are starting from an older Raspbian Jessie build. It is required to build against the QT 5.7.1 binaries. Instructions [transcribed from linuxconfig.org](https://linuxconfig.org/raspbian-gnu-linux-upgrade-from-jessie-to-raspbian-stretch-9). See there for a more detailed account.

1. All commands need to be executed as root, so open a terminal and run su to execute all commands as root:
```
sudo su root
```
2. Start by fully upgrade your current Raspbian system before you proceed with a Stretch upgrade.
```
apt-get update
apt-get upgrade
apt-get dist-upgrade
```
3. Alter `/etc/apt/sources.list` to point to stretch instead of jessie
```
sed -i 's/jessie/stretch/g' /etc/apt/sources.list
```
4. Update new package index
```
apt-get update
```
5. Upgrade to stretch
```
apt-get upgrade
apt-get dist-upgrade
```
6. Reboot
```
reboot
```