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

### Tmux test

1. In Sublime Terminus, type tmux to have shell inside the server. A green line will appear.
2. Close and reopen Sublime to test
3. ssh into tmux again and a new session (“1”) will be created
4. Type tmux a -t 0 to take you back to the first session. 
5. To exit your tmux session, press [Ctrl+D].