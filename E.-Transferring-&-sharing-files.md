All work will primarily be done on your personal EML server. You will need to pull project files that are shared primarily on GoogleDrive's "Shared drives" `udpdata` directory and secondarily on EML's `udp` server. The EML drive has 1tb of storage while GoogleDrive storage is unlimited. This means that we will only keep necessary files on EML, like the extremely large DataAxle datasets or current project files, so they can be called directly from `udp` onto your personal EML server. All files that are located on the `udp` server should have a copy on GoogleDrive so they can be pulled at a later date. 

# Google Drive ↔ EML

### JupyterHub
Open a virtual desktop in Jupyter by selecting `New` (top right) and then `desktop`. Open a browser and navigate to the Google Drive folder your file is located in. Download the file, then locate the file location and move it to the folder you want to store it in within the server.

### Command Line
Use the [`gdrive`](https://linuxnewbieguide.org/using-google-drive-from-the-linux-command-line/) command line tool to download or upload files from/to Google Drive.

### R
Use the [`googledrive`](https://googledrive.tidyverse.org/) package to download or upload files from/to Google Drive.

# Your local machine ↔ Either EML server
## Local machine → Server
In the terminal of either your local machine or the server, enter `scp [local filepath/filename.ext] udp@[hostname].berkeley.edu:[remote filepath/filename.ext]` (hostnames listed [here](https://eml.berkeley.edu/servers)). Alternatively, you can navigate to the folder the file is located in (on your local machine) and you can just type the filename, ignoring the local file path.

## Server → Local machine
In the terminal of either your local machine or the server, enter `scp udp@[hostname].berkeley.edu:[remote filepath/filename.ext] [local filepath/filename.ext]`.

**_Reminder: Under no circumstances should data with personally identifiable information (PII) be located on your local machine at any time. This goes against IRB policy and is a fireable offense._**

# Personal EML server ↔ UDP EML server

You can transfer files from the UDP server to your personal server while on either your personal server or the UDP server, but to transfer files from your personal server to the UDP server, you'll have to be on the UDP server.

## If you're on the UDP server:

* UDP server → personal server: `scp /accounts/projects/timthomas/udp/data/[github-org-name]/[repo-name]/[filename.ext] [your name]@[hostname].berkeley.edu:~/data/[github-org-name]/[repo-name]`
* Personal server → UDP server: `scp [your name]@[hostname].berkeley.edu:~/data/[github-org-name]/[repo-name]/[filename.ext] /accounts/projects/timthomas/udp/data/[github-org-name]/[repo-name]`

## If you're on your personal server:

* UDP server → personal server: `scp /accounts/projects/timthomas/udp/data/[github-org-name]/[repo-name]/[filename.ext] ~/data/[github-org-name]/[repo-name]`
* Personal server → UDP server: *not allowed*