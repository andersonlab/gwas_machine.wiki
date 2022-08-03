This is an overview of the steps in the QC pipeline, specifically for the IBDBR (TO-DO: add specific .json file for the eQTL analysis)

# Input Data

The input data for the IBDBR pre-imputation quality control pipeline will come from the raw data (VCF files) that is transferred by the IBDBR team to the Sanger FARM and deposited on lustre. This data is located in the directory `/lustre/scratch123/hgi/projects/ibdgwas_bioresource/genotyped_data/raw/`

# Output Data

The output of this data will be mainly two sets of VCFs (merged across all chr's) prepared specifically for imputation on the Sanger imputation server (https://www.sanger.ac.uk/tool/sanger-imputation-service/). One VCF for the EUR subset of the data and the remainder of the data for all Non-EUR samples (as defined by this pipeline).

# Reference Data

The reference data used for this pipeline is located in `/lustre/scratch123/hgi/projects/gwas_machine/gwasmachine/Reference_Data`. This data mostly comprises of the 1000 Genomes data, and can be processed by the function: `prepare_reference_data()`.

## Pipeline Overview

The overall pipeline to process the batches data from IBDBR is done by calling:

```
ibdbr_qc_pipeline(working_directory,batch_old,batch_new,parameter_file)
```

This pipeline will run and export all intermediate (and final output data) to a specified writeable working directory on the FARM. `batch_old` and `batch_new` are by default the most recent data received by the Sanger from the BR team (this is up to b20 as of August 2022). Lastly, parameter_file is an optional (.json) file which when provided will overwrite the default QC parameters specified in the functions that are included below. The format of the parameter_file is described in the section **Specifying Non-Default QC Parameters**.
This pipeline contains a number of steps each of which will be further described below in this wiki. 

In brief, the pipeline perform the following (sequential steps), which are:

1. Merging IBDBR batches
2. Updating Sample IDs
3. Keep Specific SNPs
4. Keep only ATCG SNPs
5. Aligning SNPs to Positive Strand

### Merging IBDBR batches

IBDBR 

## Specifying Non-Default QC Parameters

Running the above pipeline with user-defined QC parameters can also be done with the use of an additional (and optional) .json parameter file which will be read into the pipeline to override the default QC parameters.

This file looks like:

The possible default parameters that can be changed are:

WIP -- talk to the team (and Tobi) about specific parameters that he and others might wish to be changed.



