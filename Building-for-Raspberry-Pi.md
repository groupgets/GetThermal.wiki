These instructions detail how to build GetThermal for Raspberry Pi. This was done on a Pi Zero W running starting out with Raspbian Jessie.

## 1. Upgrade to Raspbian Stretch (testing)

This is required to build against the QT 5.7.1 binaries. Instructions [transcribed from linuxconfig.org](https://linuxconfig.org/raspbian-gnu-linux-upgrade-from-jessie-to-raspbian-stretch-9). See there for a more detailed account.

1. Start by fully upgrade your current Raspbian system before you proceed with a Stretch upgrade.
```
apt-get update
apt-get upgrade
apt-get dist-upgrade
```
2. Alter `/etc/apt/sources.list` to point to stretch instead of jessie
```
sed -i 's/jessie/stretch/g' /etc/apt/sources.list
```
3. Update new package index
```
apt-get update
```
4. Upgrade to stretch
```
apt-get upgrade
apt-get dist-upgrade
```
