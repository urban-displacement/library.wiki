Below is a diagram that explains:
* how/where data should be stored, transferred, and exported
* how/where code should be written and run
* how/where Github repositories should be cloned and updated



![workflow image](https://github.com/urban-displacement/UDP-template/blob/main/docs/EML_server_flowchart.PNG)

## Setup

    a. Make sure you have access to the UDP EML server and also set up a personal EML account (see `EML server setup & access` page). Make sure you have at least 500 GB of storage on your personal EML account

    b. Clone the Github repository on your local machine and personal EML account (inside a directory you create: `git/urban-displacement`)
    
    c. Set up Sublime Text on your local computer (see `Writing & running scripts` page)

## Data

    a. All raw files will be stored in the shared udpdata Google Drive `raw` folder. To access them, you'll need to transfer them to either the UDP or your personal EML server using the `gdrive` command in the terminal or the `googledrive` function in R (see `Transferring files` page for instructions). If a data file is stored in multiple locations, make sure the filepath is identical in all locations, to avoid filepath issues (see `Filepath protocol` page).

    b. **NEVER STORE RAW DATA WITH PERSONALLY IDENTIFIABLE INFORMATION (PII) ON YOUR LOCAL COMPUTER, EVEN TEMPORARILY. THIS GOES AGAINST THE IRB AND IS A FIREABLE OFFENSE**

## Coding & Github

    a. The Github repository should contain all of the scripts for the project. You'll need a clone of the repository on your local computer, on your personal EML server, and possibly on the UDP EML server. You should consistently push/pull/merge to make sure your repositories are up-to-date (see `Using Github` page for more specific instructions). For example, if you’re running code from scripts located on your personal EML server, make sure the repository in the personal EML is up-to-date first. If you’re running code from scripts located on your local machine, make sure the repo on your local machine is up-to-date first.

    b. There are multiple platforms you can use to write code. Sublime Text is recommended - these scripts will exist in the Github repository that's located on your local computer, but you'll run these scripts on your personal EML server using the "terminus" in Sublime. You'll only need to write or run code on your personal EML server if you need to create plots or maps; in this case you'd use RStudio (accessible in the server through JupyterHub). See the `Writing & running scripts` page for more information.