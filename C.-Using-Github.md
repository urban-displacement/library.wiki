### Resources
* [Software Carpentry course](https://swcarpentry.github.io/git-novice/) on using git
* [Explanation of Github workflow](https://docs.github.com/en/get-started/quickstart/github-flow)
* [Unix training](https://swcarpentry.github.io/shell-novice/) (for using the terminal)

## Clone a Github repo
One of the first things you'll need to do when starting a new project is clone the project's Github repository on your local machine and your personal EML server. You'll likely also want to clone it on the udp EML server as well. Before following the below instructions, make sure you've already set up an ssh key (see [EML server setup & access](https://github.com/urban-displacement/UDP-template/wiki/2.-EML-server-setup-&-access)).

1. On either your local machine or the EML server, create a directory called `git`; within this folder create a folder called either `urban-displacement` or `evictionresearch` (depending on what you're working on). The parent `git` folder can be located anywhere that's convenient for you; we just want this part of the filepath to be consistent so we don't have to constantly change the filepath string in scripts (see [Filepath protocol](https://github.com/urban-displacement/UDP-template/wiki/7.-Filepath-protocol) for a more detailed explanation).
2. In any internet browser, navigate to the remote repository ("repo"). This is the online version of the repo that you'll pull from and push to. Click the `Code` button near the top right, then copy the URL that appears.
3. In the terminal, navigate to the folder you want to clone the repository into (either `urban-displacement` or `evictionresearch`) and clone the repo here by entering `git clone [URL copied from remote repo]`. The filepath for the directory should look like this: `git/[urban-displacement OR evictionresearch]/[repo_name]`. If you're cloning the repo onto the UDP EML server, you'll need to insert your name, as it appears in the `.ssh` folder in the server, into the URL, like this: `git clone git@github.com-[your first name, as it appears in the .ssh folder]:[urban-displacement OR evictionresearch]/[repo name].git`.

    a. To determine what exact format your name appears in within the `.ssh` folder, navigate to the `.ssh` folder using the server terminal (make sure you're in the root directory, then type `cd .ssh`) and see what's inside it (`dir`).

## Branching

You should never edit the `main` branch directly - you should always edit scripts in a personal branch that you create, and then create pull requests to merge them into `main`. A new branch should be created for each distinct rounds of edits and then deleted when those edits are merged to `main` and the branch is no longer relevant. Branches can be created either on your local machine or on the server, but for a branch to be located on both the server and your local machine you'll need to make sure it's accessible to both via the remote repo.

### To create a new branch, enter the following into the terminal:
1. `git branch` (this prints the branch you’re on; make sure you’re on the `main` branch and if not, switch to it by typing `git checkout main`)
2. `git pull` (pulls from remote version of main branch to keep your local version of the main branch up to date)
3. `git checkout -b [branch_name]` (`b` creates new branch called `[branch_name]` and `checkout` switches to this branch. This branch contains all the same versions of files as are located on the `main` branch, but you can now make changes to this new branch that won't show up in the `main` branch)
4. You can now edit or create files in your branch

Because we want to review each other's code before merging branches into the `main` branch, you should never merge your branch into the `main` branch on your local machine or server before pushing changes to the remote repo. Instead, follow these steps to create a pull request once you've made changes to your personal branch:
1. `git add .` (adds everything new -- in this case, my new file -- to current branch. You can always enter `git status` to check the status of what’s been added)
2. `git commit -m "[message about your changes]"` (commits changes to your branch)
3. `git push` (pushes changes from the local version of your personal branch to the remote version of your personal branch, without affecting the `main` branch)
7. In the remote GitHub repository (the one you can access through your browser), there should be a message at top of the screen saying that you pushed changes. There should be an option to “Compare and pull request”. Click on this, write a name and description for your pull request, and select someone who you want to review your code (this will usually be Tim). Make sure the pull request would merge your personal branch with the `main` branch. The reviewer will then review the changes and merge your branch to the main branch.