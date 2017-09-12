# What's an allocation?

The Summit supercomputer tracks how many of the system's computing hours you use through a concept called an [allocation](https://www.rc.colorado.edu/support/user-guide/allocations.html).  Other HPC systems you may have used, like CSU's Cray or any of the Statistic's department's linux workstations, do not do this.  Summit tracks the computing time you have used to better distribute resources.

Summit's [user guide](https://www.rc.colorado.edu/support/user-guide) describes how its [allocations](https://www.rc.colorado.edu/support/user-guide/allocations.html) work, but doesn't clearly show you how to check your allocation or think about what this means.

# Check your allocation

CU's research computing group has many [computing systems](https://www.rc.colorado.edu/support/user-guide/compute-resources.html), each with their own separate allocations.  You probably have an allocation on the Summit system.  The following code will display your allocation use information:

    module load slurm/summit
    sshare -U $USER

