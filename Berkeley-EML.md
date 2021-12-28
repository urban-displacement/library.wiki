# Instructions for Working with UDP Server
The UDP workflow uses both the server (for storing data) and GitHub (for storing code). You will need access to both and push/pull changes to both regularly.

## EML Account creation 
UC Berkeley's Econometrics Laboratory (EML) hosts the university's servers where our files are collectively stored. You should make your own account and get access to the UDP server, but alternatively you can use the collective UDP account.
### Steps: 
1. **Make a personal account** - Complete this [form](https://eml.berkeley.edu/account) to request a personal EML account.
2. **Generate a SSH public/private key pair (from Rowilma, rowilma@econ.berkeley.edu)** - Follow the instructions below to create your SSH key, then email it to Rowilma so that she can add your access to the UDP account. 
    a. Enter the following commands in the terminal and follow the prompts:
    ```
    <probit.rowilma>~% ssh-keygen -t rsa
    Generating public/private rsa key pair.
    Enter file in which to save the key
    (/srv/accounts/staff/rowilma/.ssh/id_rsa):      <- just hit return for the default
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again:
    Your identification has been saved in
    /srv/accounts/staff/rowilma/.ssh/id_rsa.
    Your public key has been saved in
    /srv/accounts/staff/rowilma/.ssh/id_rsa.pub.
    ```
    b. A passphrase should be a minimum of 10 characters, include
at least one blank space, and include at least one upper case.
Please do not use a null passphrase.

    c. Please send Rowilma the id_rsa.pub so that she can add it to the project account. Please note: SSH access give you global permissions. To avoid collisions (because there are multiple users), please do your work only in your designated subdirectories. Do not read/write or mv/rm any files or directories that do not belong to you.


## Accessing data
The `udp` server holds all the raw data. After getting access you should be able to pull the data from `@udp` within your personal account. When you are done, `rsync` any new data back to the `udp/data/projects/<project name>` directory. 



## Setup GitHub SSH key in EML UDP Server
1. Go to terminal in server and generate SSH

    a. Type `cd .ssh` to go into the .ssh folder

    b. Type `ssh-keygen -t ed25519 -C “[your Berkeley email address]”` to generate a SSH key using your email. When it says “Enter file in which to save the key”, just hit enter. Enter passphrase that you created for the UDP server

    c. Type `mv id_ed25519 [your first name]` to rename id_ed25519 using your name.

    d. Type `mv id_ed25519.pub [your first name].pub` to rename the id_ed25519.pub file using your name.

    e. Type `cat [your first name].pub` to print out the .pub SSH key.

    f. Copy the entire output

2. In the server terminal, if you type `cat config`, it shows the different github accounts connected to the server

3. Tell the server understand which key to use based on the user

    a. Type `nano config` in the terminal to open the config file

    b. Add information about your account (copy & paste from others)

    c. Control-X to exit; hit Y for yes; hit enter to save file

    d. If you type `cat config`, you should see your account listed

4. Go to Github → Settings → SSH and GPG keys → New SSH key

    a. Name it something like “UDP EML server” and paste output

### `rsync`
...Tim will fill this in soon