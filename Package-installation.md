## To people who know CSU Cray

Summit is much easier to install R and new packages than CSU Cray. Here are some reason:

1. R is installed on Summit already. (Ver 3.3.0 / Last Check: Sep/22/2017)
2. It can access CRAN repository directly,
3. It can access other repositories such as github, bioconductor too.

Why don't you switch to Summit? Let's try it!

## Library Path

HPC staffs recommend to use project directory for custom programs or libraries. In the following example, we will set the R library path under project directory. Open .bash_profile and add

> export R_LIBS="/projects/$USER/R/library"

## Installing in Interactive Console

## Installing from Source

## Installing Packages in other repositories

## Trouble Shooting

### Rmpi
The [Rmpi](https://cran.r-project.org/web/packages/Rmpi/index.html) has been the de facto standard for R parallel computing. Installation by Source is required on HPC, and need to specify the path of mpi library.

First, you need to download the source file of Rmpi. To download Rmpi ver 0.6.6:

> wget https://cran.r-project.org/src/contrib/Rmpi_0.6-6.tar.gz

Following that, run

> R CMD INSTALL Rmpi_0.6-6.tar.gz --configure-args=" \
  --with-mpi-type=OPENMPI \
  --with-mpi-include=$CURC_OPENMPI_INC \
  --with-mpi-libpath=$CURC_OPENMPI_LIB" \
  --library=$R_LIBS --no-test-load

You can download and run the following batch file to install Rmpi

> wget https://raw.githubusercontent.com/EnigmaSong/Parallel_R_Summit/master/Setting/installRmpi.sh \
> source installRmpi.sh

Note that Rmpi use openmpi module, so you have to do the followings to run your code:

> ml gcc \
> ml openmpi/2.0.1

### glmnet 

The [glmnet](https://cran.r-project.org/web/packages/glmnet/index.html) is one of the most popular package for fitting the entire lasso or elastic-net regularization path for linear regression. You have to specify fortran compiler in its installation process. If you just try to install it, you may see the following error message:

> * installing *source* package ‘glmnet’ ... \
> ** package ‘glmnet’ successfully unpacked and MD5 sums checked \
>  This package requires a fortran 90 compiler. We assume \
>  that your fortran 90 environment is set up appropriately.\
>  Reference: Section on 'Using F95 code' in R-exts manual.\
>  R_HOME is /curc/sw/R/3.3.0/lib64/R \
>     Unsupported Fortran 90 compiler or Fortran 90 \
>     compilers unavailable! Stop! \
> ERROR: configuration failed for package ‘glmnet’ \

To fix this, let R know you want to use gfortran compiler. Loading gcc library is not the solution. Instead, you need to follow [this instruction](https://stackoverflow.com/questions/29692924/how-to-pass-compiler-option-to-r-source-package-install). 

It says you need to make a file called .R/Makevars including a following line:

> FC=ifort
> FCFLAGS=-fPIC

then, you can install it successfully!