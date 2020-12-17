## Overview

First, we apply the reference confidence model of GATK4 using HaplotypeCaller, with linked de bruijn graph mode enabled. We use the GVCF feature of HaplotypeCaller to generate a GVCF file per sample. HaplotypeCaller identifies regions in our BAM files that likely contain haplotypes, and realigns reads in these regions prior to calculating genotype likelihoods and emitting calls of indel and SNP variants. All GVCF files created are then merged into a single file using CombineGVCFs, and this file is then used by GenotypeGVCFs to conduct joint genotyping on all input samples, and output in VCF format. The VCF file of jointly scored variants is then input into SelectVariants, where we invoke the GAKT best practices hard filter recommendations. Filtered variants for downstream analyses are then output to a file named filtered_variants.vcf in the variants directory.

## Usage

**_DO NOT_** include a slash at the end of any file path.  

**-O** [desired prefix of output directory]  

**-T** [number of parallel processing threads -- I recommend not exceeding number of virtualized cores]  

**-P** [ploidy of organism]

## Output Files and Directories

> OUTPUT_DIR
> > gvcfs -- contains GVCF outputs  
> > variants -- contains VCF outputs
> > > haplotypecallerBAMs -- contains haplotypecaller locally-realigned BAMs used for genotyping