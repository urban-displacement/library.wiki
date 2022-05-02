1. Use EML as much as possible
2. File path protocol is paramount to successfully working on these projects. 

## On EML

### Github

`~/git/github-org-name/repo/...`

example: `~/git/urban-displacement/displacement-measure-ca/`

### Data

`~/data/github-org-name/repo/...`

example: `~/data/evictions-study/paper_nlp/`

There are two primary file paths both in EML and `Google Drive/udpdata`

### 1. Raw files
Put primary datasets and any clean up of those datasets in this directory. 

### 2. Project files
Put any final outputs into the respective project folder

Both EML and `udp/data` file structures should resemble each other locally and online.  
e.g.: `udpdata/` or `~/data` + `/raw/infogroup/file_name.ext`  
e.g.: `udpdata/` or `~/data` + `/project/displacement_measure/file_name.ext`

In the case you're doing some primary data cleaning, you may need to produce a subfolder in the `raw` folder.   
e.g. `raw/evictions/california/clean_up/file_name.ext`

### R Working Directory with `here` package
To streamline your workflow, I suggest using the [`here`](https://here.r-lib.org/) package, which uses relative path names. In other words, if someone else opened your file through another account on a different computer while following the Sublime workflow above, the code should run with the proper file dependencies. 

`here` identifies the working directory as the top folder in the project. If you followed step (5) before running R, your `here::here()` should list the udp folder as the working directory. 

Your code for reading a file will now look something like this: `read_rds(here::here("data", "projects", "displacement_measure", "output", "merged_affh_acs.rds"))`