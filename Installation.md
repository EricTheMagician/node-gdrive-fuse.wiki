#Installation Instructions

###Requirements
Linux / MacOSX with FUSE.

**Fuse is not compatible with Windows.**

##Install Fuse
On mac, install osxfuse.

On linux, install fuse

##NodeJS:

1. npm install -g coffee-script
2. git clone https://github.com/thejinx0r/node-gdrive-fuse.git
3. cd node-gdrive-fuse
4. npm install
5. cd src
6. copy the config.json.sample to config.json and edit it. [more information](Configuration)
7. coffee fs.coffee
9. optional: coffee watch.coffee

##Unmounting
To unmount:

On OSX, `diskutil unmount YOUR_PATH`

On linux, `fusermount -u YOUR_PATH`
