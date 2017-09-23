## To people who know CSU Cray

Summit is much easier to install R and new packages than CSU Cray. Here are some reason:

1. R is installed on Summit already. (Ver 3.3.0 / Last Check: Sep/22/2017)
2. It can access CRAN repository directly,
3. It can access other repositories such as github, bioconductor too.

Why don't you switch to Summit? Let's try it!

## Installing in Interactive Console

## Installing from Source.

## Installing Packages in other repositories

## Trouble Shooting

### glmnet 

The [glmnet](https://cran.r-project.org/web/packages/glmnet/index.html) is one of the most popular package for fitting the entire lasso or elastic-net regularization path for linear regression. It uses gfortran compiler in its installation process. If you just try to install it, you may see the following error message:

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

> FC=gfortran

then, you can install it successfully!