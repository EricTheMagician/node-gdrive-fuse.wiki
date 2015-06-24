!!!!!WARNING!!!!!

Any files listed here are NOT thoroughly tested and may cause your computer to have kittens or other strange, unexpected phenomenon. You are using them at your own risk!

...with that said...

I created an Upstart configuration file for this project and it is working just fine for me.  Until it is accepted as part of the "Official" distribution, you may create this file on your own from the script listed below:

**gdrive.conf**
```
author "dellipse"
description "Upstart Script to run node-gdrive-fuse as a service on Ubuntu/Debian based systems, as well as others"

#Set username for the process. Should probably be what you use for logging in
setuid root
setgid nogroup

#This is the install directory. You need to change this to the location where you installed the the software
env DIR=/var/installs/node-gdrive-fuse/src
chdir /var/installs/node-gdrive-fuse/src

start on filesystem and net-device-up IFACE!=lo
stop on runlevel [016]

#respawn is not enabled by default, however you may choose to do so.  Your millage may vary, etc.....
#respawn

exec coffee $DIR/fs.coffee

post-stop script
    exec fusermount -u /mnt/gdrive
end script
```
