To write and run code, you have two options. While option #1 involves editing scripts on your local machine and option #2 involves editing scripts on the server, both methods involve actually _running_ code on the server.

# **Option 1: Sublime Text** _(preferred)_
[Sublime Text](https://www.sublimetext.com/) is a text editor allowing you to interface with the terminal of your local computer. This allows us to access the UDP server via the terminal without opening Jupyter in your browser. Sublime Text allows you to edit code that's stored on your local computer (in the Github repository you cloned) and then run that code on the server through your local terminal (called Terminus in Sublime). This allows you to load or export data that's located on the server, and also use the server's memory instead of your local machine's memory to run code.

*Note: Sublime works best with .R files rather than .Rmd files.*

Be sure to download the program first. [Here](https://data36.com/sublime-text-data-science-remote-server/) and [here](https://bishwarup-paul.medium.com/a-guide-to-using-r-in-sublime-text-27f78b33f872) are blog posts with more instructions. [Here](https://www.makeuseof.com/tag/sublime-text-keyboard-shortcuts-cheat-sheet/) are some useful Sublime shortcuts.

## Sublime Workflow

1. If you haven't already, install the Sublime packages SendCode and Terminus. To do this, open Sublime and enter [Ctrl+Shift+P] to open the command palette and type "Install Package Control" and click enter. Next, type “Package Control: Install Package” and then "SendCode" and "Terminus" to download them separately. Last, select Terminus using the command “SendCode: Choose Program” in command palette.
2. To use the local terminal through Terminus, enter [Ctrl+Shift+P] to open the command palette. Select “Terminus: Open Default shell in Tab (View)”. It can be helpful to make this tab another window so you can see your code in the other Sublime window.
3. Go to the terminus and type `ssh udp@[hostname].berkeley.edu` to log in (see a list of hostnames [here](https://eml.berkeley.edu/servers)). Enter your password.
4. Run tmux by typing `tmux` into the terminus to start a session (see below for more info). When you start up Sublime, you should also be running tmux, which protects you from losing your ssh connection to the server if you close your computer or lose Internet. This is important if you are running a lot of data overnight or are in between meetings. You don’t have to download anything to use tmux.
    a. tmux will only show the last part of the output when you run code. To scroll, press ctrl + b and then [ and then scroll using the up and down arrows on your keyboard (not the mouse). Press `q` to quit scrolling.
5. Type "R" and hit enter to open R in Terminus. A `>` should appear. To run code you can either type and enter R code directly in Terminus, or highlight part of the existing script and use the [Ctrl+Enter] keyboard shortcut (this will only work if your script is a .R file; this doesn't work with .Rmd files).

### [tmux cheatsheet](https://tmuxcheatsheet.com/)

### tmux instructions:
1. To open a new tmux session, in the Sublime terminus, type `tmux`. A green line should appear.
2. To see which tmux sessions are already running (you shouldn't keep them open unless you need to still work on them), enter `tmux ls`. They should be numbered.
3. To enter an existing tmux session, enter `tmux a -t [# of session]`.
4. To exit (but not kill) your tmux session, press `[Ctrl+D]` on your keyboard.
5. To kill a tmux sesion, enter `tmux kill-session -t [# of session]`.

See [tmux cheatsheet](https://tmuxcheatsheet.com/) for more tmux commands.

# **Option 2: JupyterHub**
You should only use JupyterHub to run code if you need to visualize plots or maps in real time. If you're working in JupyterHub, you can launch a Notebook (e.g. Python or RStudio) by clicking 'New' and selecting the program in the dropdown. If you select RStudio, this will open an RStudio instance and you can open files that are located on the server from there. Please note that only one person can be on a notebook on the UDP account at a time, so this method is not preferred.