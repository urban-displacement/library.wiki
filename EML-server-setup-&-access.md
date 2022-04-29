## Create an EML account

[UC Berkeley's Econometrics Laboratory (EML)](https://eml.berkeley.edu/) hosts the university's servers where our files are collectively stored. You should make your own account and get access to the UDP server.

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

## How to log into the server
Once you have access to the server, you need to know how to log in. There are two ways of doing this:

### Option 1: Using Jupyter in your browser
1. Go to https://jupyter.econ.berkeley.edu.
2. Log into either your personal EML account or the udp project account. The username for udp account is 'udp' and the username for your personal account is the beginning of your Berkeley email (everything before the @ symbol). The password is whatever you chose as your password.

### Option 2: Using the terminal on your local machine
In  your local computer's terminal, you can type `ssh [your-name]@fargo.berkeley.edu` to log into your personal EML account or `ssh udp@fargo.berkeley.edu` to log into the udp project account. You will have to enter your password. Besides "fargo", check out the [other EML hostnames](https://eml.berkeley.edu/ingrid) you can use; any EML hostname except for nerlove.berkeley.edu should give you access to the project account. If you're using Sublime Text, you can log into the server through the terminal panel, which _is_ the terminal for your local computer, just in a slightly different format.

Try to choose a host on the server that has enough total RAM and free memory so that you don't face problems when running your code. In the terminal/terminus, you can check this by typing the command `htop`, which will show you the cores (those are the bars at top) and how much they're being used; the total amount of RAM and how much is available (`Mem`); and a list of everyone using the host (see list at the bottom). To exit, try either the `F10` or `Q` key on your keyboard.

### Personal or Project Account?
While in most cases it doesn't matter which EML account you use, there are a few instances where it matters. For instance, you will only be able to write files to the server with the UDP project account. However, it's beneficial to use your personal account when pushing/pulling to GitHub so that we can keep track of who did what (rather than all changes coming from one account).

### Make sure you're working in your own personal folder within the server
If you're working within the udp project account, navigate into the ‘users’ folder. Make sure you have a folder in your personal folder called ‘git’ - if not, make one. You should clone all Git repositories into this folder. If you logged in using Jupyter in your browser, you can do this either by clicking through the different folders manually or by selecting "New" and opening up a terminal (which operates within the server) where you can navigate folders and create new ones using the command line.

## Setup GitHub SSH key

These are steps to set up an ssh key with the server, though you'll also want an ssh key for your local machine; you will have to repeat these steps twice.

*You may find these [terminal commands](https://towardsdatascience.com/17-terminal-commands-every-programmer-should-know-4fc4f4a5e20e) and [git commands](https://www.freecodecamp.org/news/10-important-git-commands-that-every-developer-should-know/) helpful.*

1. Go to the terminal in the server and generate an SSH key

    a. Type `cd .ssh` to go into the .ssh folder

    b. Type `ssh-keygen -t ed25519 -C “[your Berkeley email address]”` to generate a SSH key using your email. When it says “Enter file in which to save the key”, just hit enter. Enter passphrase that you created for the UDP server

    c. Rename files. Type `mv id_ed25519 [your first name]` to rename id_ed25519 using your name. Type `mv id_ed25519.pub [your first name].pub` to rename the id_ed25519.pub file using your name.

    d. Type `cat [your first name].pub` to print out the .pub SSH key. Copy the entire output

2. In the server terminal, if you type `cat config`, it shows the different github accounts connected to the server

3. Tell the server understand which key to use based on the user

    a. Type `nano config` in the terminal to open the config file

    b. Add information about your account (copy & paste from others)

    c. Control-X to exit; hit Y for yes; hit enter to save file

    d. If you type `cat config`, you should see your account listed

4. Go to Github → Settings → SSH and GPG keys → New SSH key

    a. Name it something like “UDP EML server” and paste output