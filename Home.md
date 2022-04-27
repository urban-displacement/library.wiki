Welcome to the UDP wiki!

This section will host common protocols and observations for work within the UDP. 

# Learn git and Github
We rely heavily on git and GitHub to run UDP projects. Check out these tutorials and flows

[How to use git and Github](https://swcarpentry.github.io/git-novice/)

[Github Workflow](https://docs.github.com/en/get-started/quickstart/github-flow)

# Path protocol

## On EML

### Github

`~/git/github-org-name/repo/...`

example: `~/git/urban-displacement/displacement-measure-ca/`

### Data

`~/data/github-org-name/repo/...`

example: `~/data/evictions-study/paper_nlp/`


# Data Curation
*Do not store data on your personal laptop, this breaches several DSA's*
## Use `data.table` for large datasets
When dealing with large data, such as the info group data, it is imperative to use `data.table` over `dplyr`. While `dplyr` is easier to use, `data.table` is much faster on data and cuts processing down to less than 10%. It has a C++ backend which greatly speeds up processing as well as built in ways to use multiple cores. 

If you are familiar with `dplyr`, this [cheat sheet](https://atrebas.github.io/post/2019-03-03-datatable-dplyr/) is a wonderful guide to see how to translate `dplyr` operations to `data.table`. 

## Moving data between Google Drive and EML

### Jupiter Hub Virtual Desktop

### Command Line: use `gdrive`

### R: use `googledrive`

# Mapping

*insert leaflet details*
