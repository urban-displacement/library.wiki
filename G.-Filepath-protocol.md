## On the udp EML server
- Code: `~/users/[your name]/git/[github-org-name]/[repo-name]`
- Data: `~/data/[github-org-name]/[repo-name]/`

## On your personal EML server
- Code: `~/git/[github-org-name]/[repo-name]`
- Data: `~/data/[github-org-name]/[repo-name]/`

## On your local machine
- Code: `~/git/[github-org-name]/[repo-name]`
- Data: `~/data` _(in general, you shouldn't store data on your local machine)_

***

It's important that we keep filepaths as consistent as possible so we don't have to constantly replace them in each other's scripts. Since project Github repos will be stored in multiple locations (on the UDP EML server, on multiple people's personal EML servers, and on multiple people's local machines), and files may be stored in multiple locations (on the UDP EML server and on multiple people's personal EML servers), it's natural that the parent directories will vary. However, there are some conventions that will make it easier to access files and scripts, regardless of where you're accessing them from. If we adhere to all of the following conventions, we can simply define a string object called `user_path` at the top of each script that requires loading or exporting data/scripts, and then load or export data/scripts by defining filepaths like so: `paste0(user_path, "[consistent-filepath]")`. Whoever is running the code can define `user_path` as needed.

## Repositories
All repositories should be located in `git/[project name]` (where project name is either `urban-displacement` or `evictionresearch`, depending on what you're working on). On the UDP EML server, the `git` folder should be located inside your personal folder in the `users` folder. For example, the full filepath for the `displacement-measure-ca` repo on the UDP EML server should be `~/users/[your name]/git/urban-displacement/displacement-measure-ca`.

## Data on the server
Data stored on the server should be located within a folder with the following filepath: `~/data/[github-org-name]/[repo-name]/`. For example, data for the NLP Evictions Study paper should be stored in `~/data/evictionresearch/paper_nlp/`. This filepath should be the same on both your personal EML server and the UDP EML server so that you can access the data from either location without needing to change the filepath in your script.

# Google Drive

Data will be stored in the shared Google Drive `udpdata` folder. Make sure you have access to this folder, which is encrypted and contains potentially sensitive data. **_Reminder: Under no circumstances should data with personally identifiable information (PII) be located on your local machine at any time. This goes against IRB policy and is a fireable offense._**

There are two main folders within this drive:

### `raw`
Put primary datasets and any clean up of those datasets in this directory. 

### `projects`
Put any final outputs into the respective project folder

In the case you're doing some primary data cleaning, you may need to produce a subfolder in the `raw` folder (e.g. `raw/evictions/california/clean_up/file_name.ext`).

# Using the `here` package in R
To streamline your workflow, you can use the [`here`](https://here.r-lib.org/) package, which uses relative path names. In other words, if someone else opened your file through another account on a different computer while following the Sublime workflow above, the code should run with the proper file dependencies. 

`here` identifies the working directory as the top folder in the project. If you followed step (5) before running R, your `here::here()` should list the udp folder as the working directory. 

Your code for reading a file will now look something like this: `read_rds(here::here("data", "projects", "displacement_measure", "output", "merged_affh_acs.rds"))`