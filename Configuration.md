#Configuring the config.json

The config file must contain a valid JSON object. <br>
If you made changes and you are not sure if it is still a valid JSON object, you can use [JSON Lint](http://jsonlint.com/). It's a tool to valid JSON objects.

The parameters that need to be changed are 

1. **email**: This is the email of the user
2. **mountPoint**: the full path to a folder where your Google Drive drive will be mounted
3. **cacheLocation**: the full path to a folder where temporary files will be saved
4. **chunkSize**: this program will download your file in small pieces, called chunks. Your temporary files will have sizes up to chunkSize. The default is 8MB (8388608 in bytes)
5. **advancedChunks**: To speed up file download, it can download a file in parallel. This means it can fetch multiple chunks at a time. This number sets the number of chunks to download.
6. **maxCache**: The watcher (coffee watch.coffee) will keep an eye on the size of your cache folder. If it gets bigger than maxCache (in MB), it will delete old files to make space for newer files.
7. **uploadChunkSize**: When uploading files, upload files in chunks of "uploadChunkSize". The default is 16MB. According to Google's Documentation, this should be a multiple of 256KB.  Anything larger than 16MB may cause Node to become unstable.
Access tokens expire after 30 days. To make it easier to get one, it should show you a link to sign in, and the rest should be handled automatically. These parameters are not used right now, but will be soon.
8. The other parameters, such as clientId, clientSecret and redirectUrl should be left the way they are, or edit them if you know what you are doing.