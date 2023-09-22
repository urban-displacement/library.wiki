# What is bash?

When you login to your EML account, the first window you will see is a shell interface with which you can enter text to interact with a computer program. 'Bash' is the name of the default shell in Linux and also the name of the command language. 

# What is a bash script?

A bash script is a series of commands written in the bash command language that can be run using `bash script_name.sh`. 

The command line interface and bash scripts can be used for many, many, many, applications and it would not be a waste of time to familiarize yourself with seemingly esoteric Unix/Linux commands. There is a free, open source course translated into several human languages from MIT called [The Missing Semester](https://missing.csail.mit.edu/). The shell, CLI, and scripting are but a few lectures of this class; the rest of it is worth looking into as well if this concept of filling in seldom-taught CS literacy is alluring to you. 

# Why would you use one?

But this article is restricted to specifically the use of bash scripts insofar as their programmatic command line interactions and job submissions. 

Suppose you want to do an operation on files with a dynamic directory name, and no amount of documentation, Stackoverflow, or generous use of recursive flags and wildcard operators are getting you any closer to your task without breaking down and taking the brute force approach. You could enter the command directly into the bash shell, press the (^) key, navigate to the portion of text that needs to be changed, manually change it, and run the command again. You can do that K times, for M files in your directories, with string edit distances of length M. This will invite up to K*M*N typographic errors and an exponentially greater amount of work than if you could write the operation *once* and do the command over a loop. 

This is *one* way to solve this problem. It is not the best, it is but a simple demonstration. You will invariably find better ways of doing things as you work more with bash. 

# How do you write them?

Suppose you are writing a script called `example.sh`

```
#!/usr/bin/bash
```
> Always start the first line of a `.sh` script with `#!/usr/bin/bash` - this informs the operating system that your script will start a bash shell. 

```
declare -a dirs=("connecticut" "delaware"  "florida" "indiana" "missouri" "ohio" "south_carolina" "texas")
arraylength=${#dirs[@]}

```
> Create an array of the subdirectories you wish to write to and the path to the parent directory

```
for ((it = 1; it < arraylength; it++)); do

FILE="/path/to/new/directory/${dirs[$it]}/filename.ext"
      
      if [ -f "$FILE" ]; then
        echo "$FILE already exists."
      else 
        echo "$FILE does not exist."
        operation /path/to/old/directory${dirs[$it]}/filename.ext $FILE
      fi
      done

```

 > Loop over the subdirectories where you expect the file to be that you wish to do `operation` on. If it is not present, then do the `operation` where the file is known to be located -> where you would like it to be. `operation` can be `scp`, `cp`, `mv`, other arguments can be added- just be sure to read the documentation of whatever it is you're doing and always try a small reprex of the command inside of the loop before iterating over a command you have not tested on a base case. 

If you navigate to the directory in which this file was created and enter the command `bash example.sh`, this script will run and you will see the `echo` statements printed to the terminal. 

# Documentation

## Bash Reference Manual

[Available here](https://www.gnu.org/software/bash/manual/bash.html). This can be quite dense, but it's a good habit to familiarize yourself with documentation and reference manuals whenever you learn a new computer language. 

## Linux Bash Shell Cheat Sheet

[Available here, from the University of Alabama](https://hpc.ua.edu/wp-content/uploads/2022/02/Linux_bash_cheat_sheet.pdf)

# Submitting jobs

_Read about the EML cluster [here](https://eml.berkeley.edu/cluster)._

Subsequent information assumes you have at least read that page and have a working familiarity with what 'SLURM', 'batch job', 'cluster', 'memory', 'priority' mean.

Suppose the operation you wish to repeat now is submitting a job to the EML cluster, because it will either 1) take more time to run than you're willing to sit at the computer in a single session, 2) requires a great deal of computational resources, 3) is effectively the same series of R commands with varying input arguments, or all of the above. 

## Examples of helper & submitter scripts:

* simple [helper](https://github.com/urban-displacement/lacp/blob/main/code/create_CPA_tables_helper.sh) & [submitter](https://github.com/urban-displacement/lacp/blob/main/code/create_CPA_tables_submitter.sh)

* slightly more complicated [helper](https://github.com/urban-displacement/lacp/blob/main/code/join_mig_helper.sh) & [submitter](https://github.com/urban-displacement/lacp/blob/main/code/join_mig_submitter.sh)

---------------------------

# One possible use case and workflow:

1. Submitting several jobs to the SLURM queue with varying commands to parallelize what would normally be a serial process. 

Suppose you know you'll have to apply the exact same function to `M` number of records, but you're only able to process `D` of them at a time. You have a good estimate that it will take `t` minutes to process `D` records, but `M >> D` so the ETA of when this would be completed is going to be at least `(M // D) * t` minutes. 

Fortunately, the order in which you process them doesn't matter, so long as they get done. It'd be nice if you could somehow partition your data into `N = ceil(M / D)` groups of size D, start `N` R sessions, then run them all consecutively. While you *can* parallelize such operations in R, that can be quite a bit of coding on top of what you've already written to have the script do what it needs to do. One way to get around this is to submit `N` jobs to the SLURM queue using a bash script that iterates through some index that corresponds with the `D` sized partition you need at a time. 

2. 

# Things to know before submitting
- you can check your job status with `squeue`, but you must be logged into the server from which you submitted your job
- unless you specifically enter print statements in the script you wish to automate, there is no other way to monitor whether or not your script is producing the expected output. It may be useful to test a small for loop or a small sample size of your data before running a script that uses a lot of time or memory

# Things to know after submission
- The EML dashboard is available [here](https://eml.berkeley.edu/monitoring)
- The general overview and SLURM dashboards will most likely suit your needs
# These steps don't quite fit your use case? 
- The EML cluster page is available [here](https://eml.berkeley.edu/cluster)
- Add it to the wiki!

To add (will be in step 2 of workflow)
- how to create helper & submitter bash scripts, pass in arguments in R script, create for-loops, etc. 
- how to run the bash scripts, which folder to run them from, etc. (navigate to folder the .sh file is located in, then type bash join_mig_submitter.sh into the terminal)
- how to print statements like "Starting..." and "This took x amount of time" and read the output with cat slurm-[job_id].out
- how to automate cancelling a job if one of them fails (scancel [job_id -- # only]). NOTE: you'll never be able to cancel a job submitted by another user, BUT if you're using the UDP server you might do this accidentally (but it's very unlikely)
give a specific example!
- how to run a job that requires a lot of memory: https://eml.berkeley.edu/cluster#bigmem
- how to run manually - for example: sbatch -C mem768g join_mig_submitter.sh [year] (if I need a lot of memory)