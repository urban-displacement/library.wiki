_Read about the EML cluster [here](https://eml.berkeley.edu/cluster)._

# What is a bash script and why would you ever use one?

From Wikipedia: 
> Bash is a [command processor](https://en.wikipedia.org/wiki/Command-line_interpreter) that typically runs in a [text window](https://en.wikipedia.org/wiki/Terminal_emulator) where the user types commands that cause actions. Bash can also read and execute commands from a file, called a [shell script](https://en.wikipedia.org/wiki/Shell_script).

Technically what you'll be writing and running are *shell* scripts, but the command processor we're using them in is Bash, hence 'bash script'.

A bash script can be used for many things, but so far their greatest advantage is that they allow for the automation of command line interactions.

# Typical use cases:

1. Submitting several jobs to the SLURM queue with varying commands to parallelize what would normally be a serial process. 

Suppose you know you'll have to apply the exact same function to `M` number of records, but you're only able to process `D` of them at a time. You have a good estimate that it will take `t` minutes to process `D` records, but `M >> D` so the ETA of when this would be completed is going to be at least `(M // D) * t` minutes. 

Fortunately, the order in which you process them doesn't matter, so long as they get done. It'd be nice if you could somehow partition your data into `N = ceil(M / D)` groups of size D, start `N` R sessions, then run them all consecutively. While you *can* parallelize such operations in R, that can be quite a bit of coding on top of what you've already written to have the script do what it needs to do. One way to get around this is to submit `N` jobs to the SLURM queue using a bash script that iterates through some index that corresponds with the `D` sized partition you need at a time. 

# Things to know before submitting
- you can check your job status with `squeue`, but you must be logged into the server from which you submitted your job
# Things to know after submission

# These steps don't quite fit your use case? 
- Read through this page to find a better fit for your needs 
- Add it to the wiki!

To add:
- how to check on jobs through [this link](https://eml.berkeley.edu/monitoring)
- how to create helper & submitter bash scripts, pass in arguments in R script, create for-loops, etc.
- how to run the bash scripts, which folder to run them from, etc. (navigate to folder the .sh file is located in, then type bash join_mig_submitter.sh into the terminal)
- how to print statements like "Starting..." and "This took x amount of time" and read the output with cat slurm-[job_id].out
- how to automate cancelling a job if one of them fails (scancel [job_id -- # only]). NOTE: you'll never be able to cancel a job submitted by another user, BUT if you're using the UDP server you might do this accidentally (but it's very unlikely)
give a specific example!
- how to run a job that requires a lot of memory: https://eml.berkeley.edu/cluster#bigmem
- how to run manually - for example: sbatch -C mem768g join_mig_submitter.sh [year] (if I need a lot of memory)