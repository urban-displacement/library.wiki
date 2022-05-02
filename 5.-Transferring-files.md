## Moving data between Google Drive and EML

### Jupiter Hub Virtual Desktop

### Command Line: use `gdrive`

### R: use `googledrive`


## Transferring files between your local machine and the server
1. Transfer files from your local machine to the server: In the terminal, type: `scp [local filepath/filename.ext] udp@quesnay.berkeley.edu:[remote filepath/filename.ext]`. Or you can navigate to the folder the file is located in (on your local machine) and you can just type the filename (and ignore the local file path)
2. Transfer files from your server to your local machine: `scp udp@quesnay.berkeley.edu:[remote filepath/filename.ext] [local filepath/filename.ext]`

## `rsync`
The `udp` server holds all the raw data. After getting access you should be able to pull the data from `@udp` within your personal account. When you are done, `rsync` any new data back to the `udp/data/projects/<project name>` directory. 
...Tim will fill this in soon