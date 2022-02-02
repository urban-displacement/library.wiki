## UDP Workflow
The UDP workflow uses both the server (for storing data) and GitHub (for storing code). You will need access to both and push/pull changes. Below is a workflow diagram for UDP and a step-by-step overview:

![workflow image](https://docs.google.com/drawings/d/e/2PACX-1vS23cH9Zek0_WpzgHls8-N6nOzDd3Jz0o7hWaCLhgH4grRXHKiNVd8J7sEv3VtFgMSZfnnJ1407fbyH/pub?w=909&h=697)

1. Setup

    a. Make sure you have access to both the UDP server and Github. Also, setting up Sublime Text is recommended. (Instructions below)

    b. Clone the project repository to your local machine (and to the server if you want to: (1) use RStudio in the server, (2) run a function script, or (3) push data to GitHub in the instance of public downloads). 

    c. Create your GitHub branch. You should have both a local branch and a remote branch.
2. Coding

    a. In your local branch, work on code and write any data or output files to the server.

    b. Once you're done working, push your changes to your GitHub branch (i.e., the remote version of your branch).

    c. Once you're done with your code files, create a pull request to merge your branch to the main branch. Someone else will review your "pull request" before committing it.
3. Updates

    a. Keep your branch updated by pulling changes from the main branch (switch to the local main branch; pull from the remote version of the main branch, switch back to your branch and then merge the main branch into your branch). You should do this before working on code or committing any changes.

    b. If you do have the repository cloned on your server (in addition to your local machine), pull changes occasionally from the remote repository.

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
1. Go to terminal in server and generate SSH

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

## Clone GitHub repo
These are steps to clone the project repo, which you will need to do on your local machine (to work on code) and on the server (so we have a copy of the code there). When cloning the repo to the server, create a personal folder and a git subfolder that looks like this: ~udp/users/your_name/git. When cloning to your local machine, make sure you have another ssh key and clone to your folder of choice. This will allow you to use Sublime by opening files locally and running them on the server.

1. Go to the repo. Click "Code", then copy the SSH key.
2. Navigate to the folder you want the repo in. On the server you can do `cd ~udp/users/your_name/git`.
3. Clone the repository by typing `git clone git@github.com-[your first name, as it appears in the .ssh folder]:urban-displacement/displacement-measure.git`

## How to edit and run code

### **Option 1: JupyterHub**
If you're working within JupyterHub, you can launch a Notebook (e.g. Python or RStudio) by clicking 'New' and selecting a program in the dropdown. Please note that only one person can be on a notebook on the UDP account at a time, so this method is not preferred.

### **Option 2: Sublime Text** _(preferred)_
[Sublime Text](https://www.sublimetext.com/) is a text editor allowing you to interface with the terminal of your local computer. This allows us to access the UDP server via the terminal without opening Jupyter in your browser. Sublime Text allows you to edit code that's stored on your local computer (in the Github repository you cloned earlier) and then run that code on the server, loading or exporting data that's located on the server.

*Note: Sublime works best with R files rather than Rmd.*

Be sure to download the program first. [Here](https://data36.com/sublime-text-data-science-remote-server/) and [here](https://bishwarup-paul.medium.com/a-guide-to-using-r-in-sublime-text-27f78b33f872) are blog posts with more instructions. [Here](https://www.makeuseof.com/tag/sublime-text-keyboard-shortcuts-cheat-sheet/) are some useful Sublime shortcuts. 

### Sublime Workflow

1. If you haven't already, in Sublime Text, install the Sublime packages SendCode and Terminus. First Enter [Ctrl+Shift+P] to open the command palette and type “Package Control: Install Package.” Type "SendCode" and "Terminus" to download them separately. Last, select Terminus using the command “SendCode: Choose Program” in command palette.
2. To use the Sublime terminal through Terminus, enter [Ctrl+Shift+P] to open the command palette. Select “Terminus: Open Default shell in Tab (View)”. It will be useful for you to make this tab another window so you can see your code in the other Sublime window.
3. Go to the terminus and type `ssh udp@fargo.berkeley.edu` to log in. Enter your password.
4. Run tmux by typing `tmux` into the terminus to start a session (see below for more info). When you start up Sublime, you should also be running tmux. If you close your computer or lose Internet, it will close your connection! This is important if you are running a lot of data overnight or are in between meetings. Use tmux to maintain your ssh connection to the terminal. You don’t have to download anything.
    
    a. tmux will only show the last part of the output when you run code. To scroll, press ctrl + b and then [ and then scroll using the up and down arrows on your keyboard (not the mouse). Press q to quit scrolling.
5. Navigate to the UDP folder with `cd ~udp`
6. Type "R" to load R in the terminus.
7. Highlight code in Sublime then use [Ctrl+Enter] to execute a command into Terminus.

### R Working Directory with `here` package
To streamline your workflow, I suggest using the [`here`](https://here.r-lib.org/) package, which uses relative path names. In other words, if someone else opened your file through another account on a different computer while following the Sublime workflow above, the code should run with the proper file dependencies. 

`here` identifies the working directory as the top folder in the project. If you followed step (5) before running R, your `here::here()` should list the udp folder as the working directory. 

Your code for reading a file will now look something like this: `read_rds(here::here("data", "projects", "displacement_measure", "output", "merged_affh_acs.rds"))`

### Helpful Commands
* [Ctrl+d] to log out
* [Ctrl+z] to exit R session

### Tmux test

1. In Sublime Terminus, type tmux to have shell inside the server. A green line will appear.
2. Close and reopen Sublime to test
3. ssh into tmux again and a new session (“1”) will be created
4. Type tmux a -t 0 to take you back to the first session. 
5. To exit your tmux session, press [Ctrl+D].

## Using GitHub: Create and merge a branch

When working on code in the repo, you should always work on your own personal branch and then merge your changes into the main branch.

### Create a new branch
1. `git branch` (this prints the branch you’re on; make sure you’re on the main branch and if not, switch using `git checkout main`)
2. `git pull` (pulls from remote version of main branch to keep your local version of the main branch up to date)
3. `git checkout -b [your_name]` (`b` creates new branch called `[your_name]` and switches to this branch)
4. You can now edit and create files in your branch.

### There are two ways to edit code on your local repo and push to the remote main branch:

#### Option 1: if you want someone else to review your code before merging your branch with main:
1. `git branch` (this prints the branch you're on; make sure you’re first on the `main` branch and do `git pull` to make sure it's up-to-date)
2. `git checkout [your_name]` (switch to your branch)
3. Edit code.
4. `git add .` (adds everything new -- in this case, my new file -- to current branch). You can always do `git status` to check the status of what’s been added.
5. `git commit -m "[some message about your changes]"` (commits changes to your branch)
6. `git push` (pushes changes to the remote version of your branch - _not the main branch_)
7. In the remote GitHub repository (the one you can access through your browser), it will say - in both the main branch and your branch - that you pushed changes and provide the option to “Compare and pull request”. Click on this, name your pull request, write a description, and select someone who you want to review your code (this will usually be Tim). Make sure the pull request is to merge your branch with the main branch. The reviewer will then review the changes and merge your branch to the main branch.

#### Option 2: if you don't want someone else to review your code before merging your branch with main (*note:* this will mean that the remote version of your personal branch will not be up-to-date unless you also push changes to it directly from your local personal branch):
1. `git branch` (this prints the branch you're on; make sure you’re first on the `main` branch and do `git pull` to make sure it's up-to-date)
2. `git checkout [your_name]` (switch to your branch)
3. Edit code.
4. `git checkout main` (this switches to the main branch)
5. `git merge [your name]` (this merges the changes to your branch into the main branch, making the main branch up to date with your changes)
6. `git add .` (adds changes)
7. `git commit -m [message]` (commits changes)
8. `git push` (pushes from local main branch to remote main branch)

## Transferring files between your local machine and the server
1. Transfer files from your local machine to the server: In the terminal, type: `scp [local filepath/filename.ext] udp@quesnay.berkeley.edu:[remote filepath/filename.ext]`. Or you can navigate to the folder the file is located in (on your local machine) and you can just type the filename (and ignore the local file path)
2. Transfer files from your server to your local machine: `scp udp@quesnay.berkeley.edu:[remote filepath/filename.ext] [local filepath/filename.ext]`

## `rsync`
The `udp` server holds all the raw data. After getting access you should be able to pull the data from `@udp` within your personal account. When you are done, `rsync` any new data back to the `udp/data/projects/<project name>` directory. 
...Tim will fill this in soon