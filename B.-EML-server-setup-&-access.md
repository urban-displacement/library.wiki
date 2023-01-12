## 1. Create an EML account

[UC Berkeley's Econometrics Laboratory (EML)](https://eml.berkeley.edu/) hosts the university's servers where our files are collectively stored. You should make your own account and get access to the UDP server.

1. **Make a personal account** - Complete this [form](https://eml.berkeley.edu/account) to request a personal EML account.
2. **Generate a SSH public/private key pair** - Follow the instructions below to create your SSH key, then email it to Rowilma del Castillo (rowilma@econ.berkeley.edu) so she can add your access to the UDP account. 
    
    a. Enter the following command in the terminal:

    `ssh-keygen -t rsa`

    and follow the prompts:

    ```
    Generating public/private rsa key pair.
    Enter file in which to save the key
    (/srv/accounts/staff/rowilma/.ssh/id_rsa):      <- just hit return for the default
    Enter passphrase (empty for no passphrase):     <- enter your passphrase
    Enter same passphrase again:                    <- enter your passphrase
    Your identification has been saved in
    /srv/accounts/staff/rowilma/.ssh/id_rsa.
    Your public key has been saved in
    /srv/accounts/staff/rowilma/.ssh/id_rsa.pub.
    ```
    b. A passphrase should be a minimum of 10 characters, include
at least one blank space, and include at least one upper case.
Please do not use a null passphrase.

    c. Send Rowilma the `id_rsa.pub` so that she can add it to the project account. Please note: SSH access give you global permissions. To avoid collisions (because there are multiple users), please do your work only in your designated subdirectories. Do not read/write or mv/rm any files or directories that do not belong to you.

## 2. Log into the server
Once you have access to the server, you need to know how to log in. There are two ways of doing this:

### Option 1: Using Jupyter in your browser
Choose Option 1 if you want to browse or create directories/files or run code using RStudio.
1. Go to https://jupyter.econ.berkeley.edu.
2. Log into either your personal EML account or the udp project account. The username for udp account is 'udp' and the username for your personal account is the beginning of your Berkeley email (everything before the @ symbol). The password is whatever you chose as your password. Under `Batch script options`, select the host you want by typing `-w [hostname]` (e.g., `-w quesnay`).

### Option 2: Using the terminal on your local machine
Choose Option 2 if you want to navigate the server without opening Jupyter, or if you're running code that exists on your local machine.

In  your local computer's terminal, you can type `ssh [your-name]@[hostname].berkeley.edu` to log into your personal EML account or `ssh udp@[hostname].berkeley.edu` to log into the udp project account. You will have to enter your password. Check out the [list of EML hostnames](https://eml.berkeley.edu/servers) you can use; any EML hostname except for nerlove.berkeley.edu should give you access to the project account. If you're using Sublime Text, you can log into the server through the terminal panel (terminus), which _is_ the terminal for your local computer, just in a slightly different format. See [Writing & running scripts](https://github.com/urban-displacement/UDP-template/wiki/4.-Writing-&-running-scripts) for more information about using terminus.

Try to choose a host on the server that has enough total RAM and free memory so that you don't face problems when running your code. In the terminal/terminus, you can check this by typing the command `htop`, which will show you the cores (those are the bars at top) and how much they're being used; the total amount of RAM and how much is available (`Mem`); and a list of everyone using the host (see list at the bottom). To exit, try either the `F10` or `Q` key on your keyboard.

### Personal or Project Account?
In general, you should use your personal EML account, not the udp EML account. However, there may be some cases in which it's necessary to use the udp account (for example, if you need to run code that loads a data file too large to be stored on your personal account). There will likely be files that are stored on both your personal EML account and the udp account; however, the filepaths should be identical in both to avoid needing to change filepaths in scripts. See [Filepath protocol](https://github.com/urban-displacement/UDP-template/wiki/7.-Filepath-protocol) for more information.

### Create your own personal folder within the udp EML server
If you're working within the udp project account, make sure you create a personal folder within the ‘users’ folder. In this folder (whose name should be your first and last name), create a subfolder called `git` and then another inside `git` called either `urban-displacement` (so `[your_name]/git/urban-displacement`) or `evictionresearch` (if you're working on evictions). You should clone all git repositories into this folder. You can create new directories by either using the command line or manually navigating to the parent directory in Jupyter and selecting `New` -> `Folder`.

## 3. Set up a GitHub SSH key on your personal EML account

### Generate SSH Key
Follow [these instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) under the `Linux` tab at the top of the page to generate an ssh key in your account. You will need to log onto your EML account either through a shell window (PC) or terminal (Mac) (`ssh [username]@fargo.berkeley.edu`) or through a terminal in Jupyter Lab. 

### Copy SSH key to GitHub
Once you've created your ssh key in your personal account, follow [these instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to copy them to GitHub online.

Navigate to your `.ssh` folder in the server. Type `cat config` to print the contents of the `config` file. If the file is blank, type `nano config` and copy this text into the file, then save it:

```
Host *
  AddKeysToAgent yes
  IgnoreUnknown UseKeychain
  IdentityFile ~/.ssh/id_ed25519
```

### Test your key by cloning a repository
After setting up your SSH key, notify Tim or Julia and they will grant you access to your first repository. Then, you will want to navigate to your home directory (`cd ~`) and create a git directory and an organization directory. By creating these directories, you will be able to use the code scripts without changing paths inside the scripts. This helps us make reproducible code. 

1. Navigate to your home directory: `cd ~`
2. In your home directory, use the `mkdir` command to create a directory: `mkdir ~/git`. Type `ls ~` to confirm that your `git` directory is in your home folder. 
3. Next, create an organization directory within your `git` directory: `mkdir ~/git/evictionresearch`. Confirm the directory was created by looking at the parent directory `ls ~/git`.
4. Now, you want to clone a repository. Go to the GitHub repository that Tim or Julia granted you access to and retrieve the clone url by clicking on the green "code" button above the folders on the Github repo. 
5. Go back into your terminal, navigate to the git organization (`cd ~/git/evictionresearch`) and then clone the repo within that directory: `git clone [clone url]` (e.g., `git clone git@github.com:evictionresearch/missouri.git`). 

If you see a series of download prompts, then you have successfully cloned the repo. Double check that the cloned repo is in your account by typing `ls ~/git/evictionresearch`.

## 4. UDP's EML account GitHub access setup

You'll likely won't need to access GitHub on the UDP account, but if you do, contact Tim to help you set that up. 

<!--- Follow these steps on both your local machine and your personal EML server to set up an ssh key that allows you to push and pull from Github. See [this website](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh) for more information about SSH keys.

*You may find these [terminal commands](https://towardsdatascience.com/17-terminal-commands-every-programmer-should-know-4fc4f4a5e20e) and [git commands](https://www.freecodecamp.org/news/10-important-git-commands-that-every-developer-should-know/) helpful.*

1. Go to the terminal in the server and generate an SSH key

    a. Type `cd .ssh` to go into the .ssh folder

    b. Type `ssh-keygen -t ed25519 -C “[your Berkeley email address]”` to generate a SSH key using your email. When it says “Enter file in which to save the key”, just hit enter. Enter passphrase that you created for the UDP server

    c. Rename files. Type `mv id_ed25519 [your first name]` to rename id_ed25519 using your name. Type `mv id_ed25519.pub [your first name].pub` to rename the id_ed25519.pub file using your name.

    d. Type `cat [your first name].pub` to print out the .pub SSH key. Copy the entire output

2. In the server terminal, if you type `cat config`, it shows the different github accounts connected to the server

3. Tell the server to understand which key to use based on the user

    a. Type `nano config` in the terminal to open the config file

    b. Add information about your account (copy & paste from others)

    c. Control-X to exit; hit Y for yes; hit enter to save file

    d. If you type `cat config`, you should see your account listed

4. Go to `Github → Settings → SSH and GPG keys → New SSH key`

    a. Name it something like “UDP EML server” and paste output --->