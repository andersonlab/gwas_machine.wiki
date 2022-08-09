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
6. Update Variant IDs
7. Adding Gender Information
8. Compare MAF with 1000G EUR
9. Sex Discrepancies Check
10. Remove Y Chromosome
11. Variant Missingness Across Studies

### Merging IBDBR batches

IBDBR data comes in the form of different batches which are first merged together before any QC is performed. These (old) batches are labelled as:
`"b04","b06","b08","b09","b10","b12","b15","b17","b18","b19"` and most recently the (new) batch: `b20`.

`merge_batches_ibdbr` is a function which takes the set of old batches and merges them together with the newest batch and stores them in `./data`. These files are merged together first as a VCF producing the output `./data/AllBatch.vcf.gz` and then converted temporarily to PLINK as `./data/AllBatch_tmp`.

### Updating Sample IDs

IBDBR data from different batches may result in multiple samples with the same sample IDs (FID and IID). In this situation we update the IDs using the function `update_sample_ids` by locating these samples and changing their IID to a value from 1-N to indicate their copy in the merged data. For instance the table below describes updating the IID of SP123 which was present across our merged data twice.
```
new_FID new_IID old_FID old_IID
SP123 1 SP123 SP123  
SP123 2 SP123 SP123
```

The output from this function is a file labelled: `./data/AllBatch`.

### Keep Specific SNPs

In the case when there are specific SNPs that may be QC'd from the final output that we would like to retain for some downstream bespoke analysis, this function will automatically keep track of these SNPs to include in the final output. Currently these SNPs included are:
`chr16:50729870_C_CC`, `chr16:50729870_CC_C` and `AX-96079897`. Specifying additional SNPs can be done as described in the section **Specifying Non-Default QC Parameters**. 

### Keep ATCG SNPs

We use PLINK to take the merged data and only include SNPs that have an A,T,C or G allele. This is accomplished with the function `keep_atcg_snps()` along with the helper script: `scripts/1_rm_non_ATCG.R` which takes as input:
The output from this function is a file labelled:  `./data/AllBatch_ATCG`.

### Align to Positive Strand
Next, we align the data to the positive strand, using BCFTOOLs fixref plugin within the function `align_positive_strand`. The output from this function gives us the file: `./data/AllBatch_ATCG_aligned`

### Update Variant IDs

Update variant ids (using chr:position_ref_alt). Remove duplicated variants - same Chr pos ref alt - remove ones with more missingness. This function uses the helper script  .`/scripts/5_rm_dup_var.R` which takes as input the aligned file `./data/AllBatch_ATCG_aligned` and outputs the file `./data/AllBatch_ATCG_aligned_nodup"`.

### Add Gender Info

Gender information to the samples is added with the helper script `scripts/5_add_gender.R`. This script takes as input the  `./data/AllBatch_ATCG_aligned_nodup` file from the previous step, and uses the phenotype file located in /`lustre/scratch123/hgi/mdt2/projects/ibdgwas_bioresource/phenotype_data/release_20220404/raw/IBD_BioRes_phenotypes_20220404.txt` to assign the gender. The output of this function is the file `./data/AllBatch_ATCG_aligned_nodup_gender`.

### Compare Frequency with 1000G EUR

Compare MAF with EUR 1000GP to deal with A/T vs C/G assignments and exclude A/T and C/G variants with MAF >0.45 (as they are hard to determine if they are incorrectly assigned). This function uses the helper script `./scripts/6_maf_comp.R`. The output of this function is: `./data/AllBatch_ATCG_aligned_nodup_gender_flip`

### Sex Discrepancies Check

Check that the gender added by the phenotype file matches the genetics of the samples. For the X chr markers, we use the script: `./scripts/7_X_var.R` which takes as input arguements: 1. work_dir; 2. hwe threshold; 3. prefix of file input; 4.output file name and for the Y chr markers, we use the file `./scripts/7_Y_var.R`. Further, this script will output with the helper script `./scripts/7_check_sex.R` which will output figures showing the confidence in the genetic sex checking.

### Remove Y Chromosome

Using the list generated in the function above, remove the Y chr variants, leading to the output file: `./data/AllBatch_ATCG_aligned_nodup_gender_flip_missinghh_nochry`.

### Remove Samples and Variants with Low Call Rate

This function uses the helper script `./scripts/9_callrate.R`.

Output of this function is the file: `./data/AllBatch_ATCG_aligned_nodup_gender_flip_missinghh_nochry_scr0.8_vcr0.8_scr0.95_vcr0.98maf0.01`

### Variant Missingness Across Studies

This is done across the IBDBR "main" batches, `b04,b06,b15,b19,b20 `. This function uses two helper scripts: `./scripts/11_sample_batch.R` and `./scripts/11_missing_per_study.R`. The first takes in 3 parameters for the helper script: 1. work_dir; 2. old batch id file; 3. new batch id. The latter helper script takes in three parameters: 1. work_dir; 2. batches investigated (only b04,b06,b15,b19,b20 were considered); 3. summary of variant missingness across batches; 4. file name of list of variants with missingness > 0.1 per study/batch.

### Removing Duplicate Samples

### PCA

### HWE

### Heterozygosity

### Split Cohort into Sub-Ancestry Groups

### Liftover to Build 37

## Specifying Non-Default QC Parameters

Running the above pipeline with user-defined QC parameters can also be done with the use of an additional (and optional) .json parameter file which will be read into the pipeline to override the default QC parameters.

This file looks like:

The possible default parameters that can be changed are:

WIP -- talk to the team (and Tobi) about specific parameters that he and others might wish to be changed.



