This document will explain the input, output and role of each of the routine functions used in the sc-genotype QC pipeline. 
In the first instance, because the data transferred to Sanger from the genotype providers is given as per-sample VCF files, we require an initial merge before the pipeline starts below to put all the samples in each batch together.

The initial genotype files are located:

`/lustre/scratch119/humgen/projects/sc-eqtl-ibd/data/genotypes/UKX16_Results/`

The merged (across sample, per plate) file is in `plate_2_oct_joint_vcf`

Note that the working directory for this QC pipeline should be in:

`/lustre/scratch119/humgen/projects/sc-eqtl-ibd/data/genotypes/qc_output`

# merge_plates

Takes plates across different genotype uploads and merges them together. Additionally, takes the merged VCF and converts to PLINK format for ease of downstream use. 

Input:  `path_to_plate_1`, `path_to_plate_2` \
Output: `merged_plates.bim`,`merged_plates.bed`,`merged_plates.fam`

# remove_non_ATCG

Removes non ATCG SNPs from PLINK file, mainly used to remove things like indels and mitochondrial SNPs \
Input:  `merged_plates`
Output: `list_indel_var_exclude` which gives a list of the SNPs excluded & `merged_plates_ATCG` which removes the SNPs from this list

# align_positive_strand

Aligns all SNPs to positive strand by first recoding to a VCF then using BCFTOOLs plugin and converting back to plink

Input: `merged_plates_ATCG`
Output: `merged_plates_ATCG.vcf`, `merged_plates_ATCG_aligned.vcf.gz` a log file from the alignment `alignment.log`, then a series of PLINK files `merged_plates_ATCG_aligned` 

# update_variant_IDs

Update variant ids (using chr:position_ref_alt); Remove duplicated variants (same Chr pos ref alt, remove ones with more missingness)

Input: `merged_plates_ATCG_aligned`
Output: Sample based missing data reported to `merged_plates_ATCG_aligned.imiss`, and variant-based missing data report written
to `merged_plates_ATCG_aligned.lmiss`

# remove_duplicated_variants

For duplicated variants(same chr, pos, ref, alt), remove the one with more missingness, for variants with same missingness, keep the first one

Input: 
Output:

# flip_allele_maf_1000G

# sex_discrepancies_check

# remove_y_chr

# check_and_remove_duplicates








