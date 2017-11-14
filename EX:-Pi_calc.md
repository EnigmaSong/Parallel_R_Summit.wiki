Here is a simple example to calculate the value $\pi$ via MonteCarlo simulations.

All of the following codes are from the reference. We will use 10 cores total in two nodes, that is 5 cores per node.

## Set sinteractive

Use [this file]() and run 

    bash sinteractive.sh

or run

    sinteractive --partition=shas --qos=normal --ntasks=10 --nodes=2

## Serial Run

[Here](../blob/master/example/pi/pi_serial.R) is the code.

    [yssong@colostate.edu@shas0150 serial]$ ml R
    [yssong@colostate.edu@shas0150 serial]$ Rscript pi_serial.R 
    pi estimate =  3.141961 
    relative error =  0.0001173884 
    total time =  9.755565 

## Parallel Run

[Here](../blob/master/example/pi/pi_parallel.R) is the parallel version of code.

    [yssong@colostate.edu@shas0150 parallel]$ Rscript pi_parallel.R 
    running parallel version with n.pts =  1e+07  and ncores =  10  ( 1e+06  pts per core) 
    pi estimate =  3.14163 
    relative error =  1.201506e-05 
    total time =  2.662582 

## pbdMPI

[Here](../blob/master/example/pi/pi_mw_pbdSapply.R) is the pbdMPI version of code.

We first need to load openmpi module

    [yssong@colostate.edu@shas0150 pbdMPI]$ ml openmpi

, then run the following code:

    [yssong@colostate.edu@shas0150 pbdMPI]$ mpirun -n 10 Rscript pi_mw_pbdSapply.R 
    Loading required package: methods
    Loading required package: methods
    Loading required package: methods
    Loading required package: methods
    Loading required package: methods
    Loading required package: methods
    Loading required package: methods
    Loading required package: methods
    Loading required package: methods
    Loading required package: methods
    Loading required package: rlecuyer
    Loading required package: rlecuyer
    Loading required package: rlecuyer
    Loading required package: rlecuyer
    Loading required package: rlecuyer
    Loading required package: rlecuyer
    Loading required package: rlecuyer
    Loading required package: rlecuyer
    Loading required package: rlecuyer
    Loading required package: rlecuyer
    COMM.RANK = 0
    running parallel version with n.pts =  1e+07  and ncores =  10  ( 1e+06  pts per core) 
    Pi approximation =  3.141956 n  relative error =  0.0001155294 
    total time =  0.5287371 

## Rmpi & SNOW



## Summary

Feel the power of parallel computing, and how powerful MPI is.

| Type | Summit (Sec) | CSU Cray (Sec) | 2013 Macbook Pro|
|------|-------------:|-------------:|---------:|
| Serial | 9.76   | 25.21 | 12.7 | 
| Parallel | 2.66  | 13.27 | 9.55 (4 Threads) |
| pbdMPI | 0.53  | - | - |
| Rmpi w/ SNOW | 0.54 | 1.61| - |

## Reference
1. Parallel R - Thomas Hauser, RMACC 2017 HPC symposium, Boulder, CO.