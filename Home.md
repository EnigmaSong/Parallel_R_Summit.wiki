This is the summary page for people in CSU Statistics how to do parallel R computing on Summit.


## What is Summit?

The Summit High-Performance Computing (HPC) system was established under NSF MRI Award #1532235 to both CSU and CU.

### Comparison to CSU Cray

|Items| CSU Cray | Summit |
|:-----|----------|--------|
|Year| 2011 | 2017 | 
|Nodes| 4 interactive | 380 "Haswell" | 
|     | 80 batch | 10 GPU          |
|     | (56 for CSU) | 5 "Hi-mem" 
|     |  | etc.  |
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

## Run R in Parallel

* [[Here|Pi_calc]] is an example to compare running time of serial, parallel, and pbdMPI versions of code.

## Reference

1. CSU HPC: https://www.acns.colostate.edu/hpc/
2. CU HPC: https://www.rc.colorado.edu/resources/compute/summit
3. Parallel R - Thomas Hauser, RMACC 2017 HPC symposium, Boulder, CO.
4. Research Computing Center, U. of Chicago - https://rcc.uchicago.edu/docs/software/environments/R/index.html#rmpi