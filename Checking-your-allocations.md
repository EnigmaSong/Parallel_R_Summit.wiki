# What's an allocation?

The Summit supercomputer tracks how many of the system's computing hours you use through a concept called an [allocation](https://www.rc.colorado.edu/support/user-guide/allocations.html).  Other HPC systems you may have used, like CSU's Cray or any of the Statistic's department's linux workstations, do not do this.  Summit tracks the computing time you have used to better distribute resources.  While Summit should never refuse to run a job for you, your jobs will run at low priority if you use more computing time than you have been allocated.

Summit's [user guide](https://www.rc.colorado.edu/support/user-guide) describes how its [allocations](https://www.rc.colorado.edu/support/user-guide/allocations.html) work, but doesn't clearly show you how to check your allocation or think about what this means.

# Check your allocation

CU's research computing group has many [computing systems](https://www.rc.colorado.edu/support/user-guide/compute-resources.html), each with their own allocations.  You probably have an allocation on the Summit system.  The following code prints detailed information about your allocation use:

    module load slurm/summit
    sshare -l -U $USER

If you want to check your remain Service Units (SU), use sreport as follows:

    [yssong@colostate.edu@shas0137 projects]$ sreport -t hours cluster AccountUtilizationByUser start=2017-01-01 Users=$USER
    --------------------------------------------------------------------------------
    Cluster/Account/User Utilization 2017-01-01T00:00:00 - 2017-10-29T23:59:59 (26089200 secs)
    Use reported in TRES Hours
    --------------------------------------------------------------------------------
      Cluster         Account     Login     Proper Name      Used   Energy 
    --------- --------------- --------- --------------- --------- -------- 
       summit     csu-general yssong@c+  Youngseok Song     45036        0 

gives you 

## What the output means

While there is a lot of output, only some of it is is immediately useful.  The following descriptions are from the sshare [man page](https://slurm.schedmd.com/sshare.html):

- RawUsage: The number of cpu-seconds of all the jobs that charged the account by the user. This number will decay over time when PriorityDecayHalfLife is defined.
- Level FS: This is the association's fairshare value compared to its siblings, calculated as Norm Shares / Effectv Usage. If an association is over-served, the value is between 0 and 1. If an association is under-served, the value is greater than 1. Associations with no usage receive the highest possible value, infinity.

The Level FS number should quickly tell you if you've used too many computing hours.  If you have used too many computing hours, your Effective Usage stat will exceed your Normalized Shares stat and your Level FS number will be less than 1.  Since the units for the Effective Usage and Normalized Shares stats are odd, the RawUsage number can help you determine how much computing time you have used.  You can compare this to the nominal number of computing hours you should be using to determine if you are using too many computing resources.  