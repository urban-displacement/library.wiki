Below is a diagram that explains:
* how/where data should be stored, transferred, and exported
* how/where code should be written and run
* how/where Github repositories should be cloned and updated

![workflow image](https://github.com/urban-displacement/UDP-template/blob/main/docs/EML_server_flowchart.PNG)

## Setup

1. Make sure you have access to the UDP EML server and also set up a personal EML account (see `EML server setup & access` page). Make sure you have at least 500 GB of storage on your personal EML account

2. Clone the Github repository on your local machine and personal EML account (inside a directory you create: `git/urban-displacement`)
    
3. Set up Sublime Text on your local computer (see [Writing & running scripts](https://github.com/urban-displacement/UDP-template/wiki/4.-Writing-&-running-scripts))

## Data

1. All raw files will be stored in the shared udpdata Google Drive `raw` folder ***(!!! As of June 2023, Google Drive is limiting storage space so we are looking for an alternative solution using Box.com. See your supervisor about this)***. To access them, you'll need to transfer them to either the UDP or your personal EML server using the `gdrive` command in the terminal or the `googledrive` function in R (see `Transferring files` page for instructions). If a data file is stored in multiple locations, make sure the filepath is identical in all locations, to avoid filepath issues (see [Filepath protocol](https://github.com/urban-displacement/UDP-template/wiki/7.-Filepath-protocol)).

2. **NEVER STORE RAW DATA WITH PERSONALLY IDENTIFIABLE INFORMATION (PII) ON YOUR LOCAL COMPUTER, EVEN TEMPORARILY. THIS GOES AGAINST HUMAN SUBJECTS IRB PROTOCOLS AND IS A FIREABLE OFFENSE**

## Coding & Github

1. The Github repository should contain all of the scripts for the project. You'll need a clone of the repository on your local computer, on your personal EML server, and possibly on the UDP EML server. You should make all edits to code in a personal branch, not the main branch, and consistently push/pull/merge to make sure your repositories are up-to-date (see [Using Github](https://github.com/urban-displacement/UDP-template/wiki/3.-Using-Github) for more specific instructions). For example, if you’re running code from scripts located on your personal EML server, make sure the repository in the personal EML is up-to-date first. If you’re running code from scripts located on your local machine, make sure the repo on your local machine is up-to-date first.

2. There are multiple platforms you can use to write code. If you use Sublime Text, which is recommended, you'll write scripts in the Github repository that's located on your local computer, but you'll run these scripts on your personal EML server using the "terminus" in Sublime. You'll only need to write or open scripts on your personal EML server if you need to create plots or maps; in this case you'd use RStudio (accessible in the server through JupyterHub). See [Writing & running scripts](https://github.com/urban-displacement/UDP-template/wiki/4.-Writing-&-running-scripts) for more information.