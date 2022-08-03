This is an overview of the steps in the QC pipeline, specifically for the IBDBR (TO-DO: add specific .json file for the eQTL analysis)

# Input Data

The input data for the IBDBR pre-imputation quality control pipeline will come from the raw data (VCF files) that is transferred by the IBDBR team to the Sanger FARM and deposited on lustre. This data is located in the directory `/lustre/scratch123/hgi/projects/ibdgwas_bioresource/genotyped_data/raw/`

# Output Data

The output of this data will be mainly two sets of VCFs (merged across all chr's) prepared specifically for imputation on the Sanger imputation server (https://www.sanger.ac.uk/tool/sanger-imputation-service/). One VCF for the EUR subset of the data and the remainder of the data for all Non-EUR samples (as defined by this pipeline).

# Reference Data

The reference data used for this pipeline is located in `/lustre/scratch123/hgi/projects/gwas_machine/gwasmachine/Reference_Data`. This data mostly comprises of the 1000 Genomes data, and can be processed by the function: `prepare_reference_data()`.

## Pipeline Overview

### Merging IBDBR batches

