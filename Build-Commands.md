## Project Setup Guide

The following commands are being used in Dellinger automation scripts. Consider them as the build&install guideline:

### Before installation install required dependencies
```bash
sudo -E apt-get update  
 sudo -E apt-get upgrade -y  
 sudo -E apt-get install -y checkinstall gh diffutils libsepol-dev flex bison gawk gcc gettext make libaudit-dev libpcre2-dev pkgconf python3 systemd xmlto libglib2.0-dev libbz2-dev libcap-dev libcap-ng-dev libcunit1-dev python3-dev python3-pip python3-setuptools python3-wheel ruby-dev swig
```
### Run prebuild commands
```bash
echo "prebuild skipped"
```
### Run build commands
```bash
make clean distclean
```
### Install
```bash
make DESTDIR=~/obj install install-rubywrap install-pywrap
```