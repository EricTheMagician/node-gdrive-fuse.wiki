#This page is outdated
The information contained on this page is outdated. Please refer to https://github.com/thejinx0r/node-gdrive-fuse/wiki/Installation for the latest installation

This page is being kept while in transition to a newer version

#Installation Instructions

###Requirements
This code has been designed and is tested to work on the following Operating Systems:  
* Apple OS X 10.x  
* Ubuntu Server 12.04 LTS 
* Ubuntu Server 14.04.1 LTS  
* Arch Linux

**This code is not compatible with Windows.**

##Prerequisite Software
On Apple OS X, you need to install git, osxfuse, npm (+nodejs), pkg-config, build-essential and concurrencykit.

On Ubuntu Server, you need to make sure the following packages are installed:

* git
* npm (+nodejs)
* pkg-config
* build-essential
* fuse
* libfuse-dev
* libck0
* libck-dev

You can use these commands to install them all under root on a fresh system:

`sudo add-apt-repository ppa:chris-lea/node.js`

`sudo apt-get update`

`sudo apt-get install nodejs`
 

`sudo apt-get install git pkg-config build-essential fuse libfuse-dev`

`sudo apt-get install libck0 libck-dev`

Concurrency Kit (_libck0_ and _libck-dev_) is included in the base repositories for Ubuntu 14.10 (Utopic Unicorn) and later.  You will need to manually install it on earlier versions of Ubuntu and on Debian.  Please visit [this page](https://github.com/thejinx0r/node-gdrive-fuse/wiki/Manually-installing-Concurrency-Kit-on-Ubuntu-and-Debian) for instructions.

Also, due to a package conflict within Ubuntu, node.js is referred to as 'nodejs' instead of 'node' on this platform.  You _may_ need to create the following symbolic link (assuming you are not using the Ubuntu 'node' package on your system)

`ln -s /usr/bin/nodejs /usr/bin/node`

`ln -s /usr/bin/nodejs /usr/local/bin/node`

You _may_ need to create the following symbolic link too:

`ln -s /usr/bin/npm /usr/local/bin/npm`
  
For other 'flavors' of Linux, you may need to install additional packages or make other configuration changes.  If you find yourself in this situation and have solved any issues, please share your findings.  
  
If you have a working set of instructions for other environments, please contact the author.
  
  
##NodeJS:

1. `npm install -g coffee-script`
2. `git clone https://github.com/thejinx0r/node-gdrive-fuse.git`
3. `cd node-gdrive-fuse`
4. `npm install`
5. cd src
6. (optional) copy the config.json.sample to config.json and edit it as required. [more information](Configuration)
7. `coffee client.coffee` (1st time only) 
  1. On first load, you will be presented with a [link to a google authentication page](https://accounts.google.com/o/oauth2/auth?access_type=offline&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdrive&approval_prompt=force&response_type=code&client_id=520595891712-ofd914r711g7cuq8uofet8ekf7mneo2g.apps.googleusercontent.com&redirect_uri=http%3A%2F%2Fdevbox.example.com%2F)
  2. Visit this link and follow the steps to authenticate your account to allow GDriveFS to access your files.
  3. Copy the access code as indicated by the pop up window and paste it in the terminal. Press enter and it should say "Access Token Set".
7. `coffee fs.coffee`

##Unmounting
To unmount:

On OSX, `diskutil unmount YOUR_PATH`

On linux, `fusermount -u YOUR_PATH`