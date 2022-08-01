gwas_machine is (mainly) an R package which can be installed in two manners, as described below.

1. Installed with devtools. To run this on the FARM perform the following steps after ssh'ing onto the head, note that this needs to be done in a similar manner as to other R package installations on the farm (ie through a bionic-dev environment, please see: https://ssg-confluence.internal.sanger.ac.uk/display/FARM/R for details).
```
> ssh bionic-dev64
> /software/bin/R
> library(devtools)
> install_github("https://github.com/andersonlab/gwas_machine")
```
2. Run through a singularity VM, talk to me (Marcus, mt27@sanger.ac.uk) if you require help setting up this option on your machine (WIP)