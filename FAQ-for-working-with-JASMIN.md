# FAQ for working with JASMIN 

This post is a collection of frequently asked questions about working with JASMIN.
This is not intended to be a comprehensive guide, but rather a quick reference for common issues we (IE Students) encounter when working with JASMIN.

For a full guide on how to use JASMIN, please refer to the [JASMIN User Guide](https://help.jasmin.ac.uk/docs/).

# How do I run a Job on JASMIN?

Everytime you want to compute something on JASMIN, this needs to happen through a job.
A job is a script that defines what you want to compute, and how you want to compute it.
To run a job, you need to create a job script, which is a text file that contains the commands you want to run.

This is needed because JASMIN works with SLURM, which is a job scheduler that manages the resources on JASMIN. Everytime you submit a job, it will be queued and run when the resources are available.

- See the [JASMIN User Guide](https://help.jasmin.ac.uk/docs/batch-computing/how-to-submit-a-job/) for more information on how to submit jobs.


# My Vs Code Session does not work

First, open VS Code’s settings using either the command palette ( Ctrl/Command+Shift+P then search for Open Settings (UI)) or by clicking on the cog wheel icon (usually at the bottom left of the window) and choosing “Settings”.
Search for remote.ssh use server or navigate using the sidebar on the left to find the following two settings:
Extensions > Remote - SSH > Use Exec Server
Extensions > Remote - SSH > Use Local Server
Untick the first one and try connecting again. If this doesn’t work, try unticking the second one too, which will hopefully fix the issue.


