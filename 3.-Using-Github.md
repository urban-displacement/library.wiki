[How to use git and Github](https://swcarpentry.github.io/git-novice/)

[Github Workflow](https://docs.github.com/en/get-started/quickstart/github-flow)

## How to clone a GitHub repo

These are steps to clone the project repo, which you will need to do on your local machine (to work on code) and on the server (so we have a copy of the code there). When cloning the repo to the server, create a personal folder and a git subfolder that looks like this: ~udp/users/your_name/git. When cloning to your local machine, make sure you have another ssh key and clone to your folder of choice. This will allow you to use Sublime by opening files locally and running them on the server.

1. Go to the repo. Click "Code", then copy the SSH key.
2. Navigate to the folder you want the repo in. On the server you can do `cd ~udp/users/your_name/git`.
3. Clone the repository by typing `git clone git@github.com-[your first name, as it appears in the .ssh folder]:urban-displacement/displacement-measure.git`

## Pulling, pushing, merging, and branches

When working on code in the repo, you should always work on your own personal branch and then merge your changes into the main branch. Keep your branch updated by pulling changes from the main branch (switch to the local main branch; pull from the remote version of the main branch, switch back to your branch and then merge the main branch into your branch). You should do this before working on code or committing any changes. If you do have the repository cloned on your server (in addition to your local machine), pull changes occasionally from the remote repository.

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