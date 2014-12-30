#Manual installation instructions for Concurrency Kit
Packages for Concurrency Kit (_libck0_ and _libck-dev_) is included in the base repositories for Ubuntu 14.10 (Utopic Unicorn) and later. You will need to manually install it on earlier versions of Ubuntu and on Debian. 

##Download
To install it on older versions, download the latest version available [here](https://launchpad.net/ubuntu/+source/ck)

At the time of writing, the latest x86-64 bit version is 0.4.4-1: [libck0](https://launchpad.net/ubuntu/+archive/primary/+files/libck0_0.4.4-1_amd64.deb), [libck-dev](https://launchpad.net/ubuntu/+archive/primary/+files/libck-dev_0.4.4-1_amd64.deb)

At the time of writing, the latest x86-32 bit version is 0.4.4-1: [libck0](https://launchpad.net/ubuntu/+archive/primary/+files/libck0_0.4.4-1_i386.deb), [libck-dev](https://launchpad.net/ubuntu/+archive/primary/+files/libck-dev_0.4.4-1_i386.deb)

##Installation
to install:
open a terminal, change directories to where it was downloaded, and run the following to install it

64bit:
`dpkg -i libck0_0.4.4-1_amd64.deb libck-dev_0.4.4-1_amd64.deb`

32bit:
`dpkg -i libck0_0.4.4-1_i386.deb libck-dev_0.4.4-1_i386.deb`
