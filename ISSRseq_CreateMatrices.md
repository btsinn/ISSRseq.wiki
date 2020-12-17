## Overview

ISSRseq_CreateMatrices.sh uses vcf2phylip to coerce filtered_SNPs.VCF created by ISSRseq_AnalyzeBAMs.sh into SNP data matrices. The user provides a minimum number of samples that a SNP must be identified from in order to be included in the output matrices (see the -S parameter, below). Matrices are saved in the matrices directory and are exported in FASTA, PHYLIP, NEXUS, and binary NEXUS formats. This script can be run several times with the user providing a different value for -S during each run -- the results of each run will also be saved in matrices. The user-supplied value of -S will be included in the file name of the output matrices (for example, -S 1 will result in matrices named filtered_SNPs.min1.nexus, etc.).

See the [R analyses for ISSRseq page](https://github.com/btsinn/ISSRseq/wiki/ISSRseq-R-Analyses) for a tutorial of how to use the data sets generated here for population genomic analyses using R.

## Usage

**_DO NOT_** include a slash at the end of any file path.  

**-O** [desired prefix of output directory]  

**-T** [number of parallel processing threads -- I recommend not exceeding number of virtualized cores]  

**-S** [minimum number of samples a SNP must be identified in to be included in output matrices]


## Output Files and Directories

> OUTPUT_DIR
> > matrices -- contains PHYLIP, NEXUS, binary NEXUS, and FASTA formatted SNP matrices