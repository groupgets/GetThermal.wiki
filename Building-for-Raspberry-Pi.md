These instructions detail how to build GetThermal for Raspberry Pi. This was done on a Pi Zero W starting out with Raspbian Jessie, but should work on others (presuming you're starting out with Jessie).

## 1. Upgrade to Raspbian Stretch (Raspbian 'testing' branch)

This is required to build against the QT 5.7.1 binaries. Instructions [transcribed from linuxconfig.org](https://linuxconfig.org/raspbian-gnu-linux-upgrade-from-jessie-to-raspbian-stretch-9). See there for a more detailed account.

1. All commands need to be executed as root, so first su, to keep it simple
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
6. For the Zero-W, I also had to fix up the brcmfmac firmware
```
wget https://raw.githubusercontent.com/RPi-Distro/firmware-nonfree/master/brcm80211/brcm/brcmfmac43430-sdio.txt -O /lib/firmware/brcm/brcmfmac43430-sdio.txt
```
7. Reboot
```
reboot
```

## 2. Install development packages

```
sudo apt-get install qt5-default qtmultimedia5-dev qtdeclarative5-dev qml-module-qtquick-controls2 qml-module-qtmultimedia qml-module-qtquick-layouts qml-module-qtquick-window2 qml-module-qtquick-templates2 qml-module-qtgraphicaleffects libusb-1.0-0-dev cmake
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