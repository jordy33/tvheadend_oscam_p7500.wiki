### Step 1.Install ubuntu server
```
http://releases.ubuntu.com/16.04/
```

### Step 2.Install prof7500 drivers in ubuntu 16.04

Modify ~./bashrc
```
vim ~./bashrc
```
Insert the following lines
```
export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
```
Creating v4l
```
sudo apt-get update
sudo apt-get upgrade

sudo reboot

sudo apt-get install git build-essential linux-headers-generic ncurses-dev libproc-processtable-perl fakeroot libelf-dev libssl-dev bison flex pigz

sudo apt-get install bc xmlto kmod dpkg-dev

git clone https://bitbucket.org/updatelee/v4l-updatelee

cd v4l-updatelee

sudo make clean
sudo make localmodconfig
sudo make menuconfig
sudo make deb-pkg
sudo dpkg -i ../linux-*deb
cd firmware
sudo make install
```
