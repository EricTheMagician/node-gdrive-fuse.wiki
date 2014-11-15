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
  1. On first load, you will be presented with a [link to a google authentication page](https://accounts.google.com/o/oauth2/auth?access_type=offline&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdrive&approval_prompt=force&response_type=code&client_id=520595891712-ofd914r711g7cuq8uofet8ekf7mneo2g.apps.googleusercontent.com&redirect_uri=http%3A%2F%2Fdevbox.example.com%2F)
  2. Visit this link and follow the steps to authenticate your account to allow GDriveFS to access your files.
  3. Eventually, you will be redirected to a missing page that looks something like "http://devbox.example.com/?code=accesscode123456"
  4. Copy everything that is after "code", e.g. "accesscode123456" and paste it in the terminal. Press enter and it should say "Access Token Set".
8. optional: coffee watch.coffee

##Unmounting
To unmount:

On OSX, `diskutil unmount YOUR_PATH`

On linux, `fusermount -u YOUR_PATH`
