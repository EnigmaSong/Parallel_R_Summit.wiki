This is the summary page for people in CSU Statistics how to do parallel R computing on Summit.

## What is Summit?

The Summit High-Performance Computing (HPC) system was established under NSF MRI Award #1532235 to both CSU and CU. 

> Summit is a heterogeneous supercomputing cluster based primarily on the Intel Xeon "Haswell" CPU, with additional NVidia Tesla K80 and high-memory nodes and, in the future, an Intel Xeon Phi "knights landing" MIC component. It replaces Janus as Research Computing's flagship computational resource. All nodes sit on a first-generation Intel Omni-Path Architecture interconnect which also provides access to an IBM GPFS Parallel scratch file system. - [CU research Computing](https://www.rc.colorado.edu/resources/compute/summit)

### Comparison to CSU Cray

|Items| CSU Cray | Summit |
|:-----|----------|--------|
|Year| 2011 | 2017 | 
|Performance| 25TFlop/s (peak) | 400TFlop/s (peak)
|Nodes| 4 interactive | 380 "Haswell" | 
|     | 80 batch | 10 GPU          |
|     |  | 5 "Hi-mem" 
|     |  | etc.  |
|     | 56 batch nodes for CSU | 0.9*0.25= 22.5% of nodes for CSU      |
|     | 8 batch nodes shared by CSU and Woodward | 0.9*0.75= 67.5% of nodes for CU      |
|     | 16 batch nodes for Woodward | 10% of nodes for RMACC    |
| CPU nodes | batch | "Haswell" |
| Cores | 32/node | 24/node |
| RAM |32 GB/node | 128 GB/node |
| | ? |200 GB SATA SSD/node|
| GPU nodes | no | yes |

Here is a simple R benchmark to compare two system. (add later)

## Setting

1. Get Summit account.
* Follow the instruction in https://www.acns.colostate.edu/hpc/summit-get-started/

2. Set .bash_profile (option)
* Set R library Path
* Set a shortcut to your project folder
* [Here](Parallel_R_Summit/Setting/.bash_profile) is a sample .bash_profile file. 

3. Install Core packages.
* We can install R packages via CRAN or their source link. It is a great advantage of using Summit since CSU Cray cannot download R packages from CRAN or specific url.

    wget **URL**

See [[Package Installation]] for more about package installation.

## Examples: Run R in Parallel 

We introduce a few example to compare running time of serial, parallel, pbdMPI and Rmpi versions of code.

* [[Pi_calc|EX: Pi_calc]]: Pi calculation via Monte Carlo simulations. Use Slurm's interactive session job(sinteractive) and batch.
* [[Hello_Rmpi|EX: Hello_Rmpi]]: the classic "Hello World" example with Rmpi.
* [[SN_power|EX: SN Power]]: Power computation for testing on skew normal distribution. (From SOARS talk in 2015 Fall by Josh Hewitt)

## Reference

1. CSU HPC: https://www.acns.colostate.edu/hpc/
2. CU HPC: https://www.rc.colorado.edu/resources/compute/summit
3. Parallel R - Thomas Hauser, RMACC 2017 HPC symposium, Boulder, CO.
4. Research Computing Center, U. of Chicago - https://rcc.uchicago.edu/docs/software/environments/R/index.html#rmpi