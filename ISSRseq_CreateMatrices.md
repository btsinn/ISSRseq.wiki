## Overview

ISSRseq_CreateMatrices.sh takes the output of 

## Usage

**_DO NOT_** include a slash at the end of any file path.  

**-O** [desired prefix of output directory]  

**-T** [number of parallel processing threads -- I recommend not exceeding number of virtualized cores]  

**-S** [minimum number of samples a SNP must be identified in to be included in output matrices]


## Output Files and Directories

> OUTPUT_DIR
> > matrices -- contains PHYLIP, NEXUS, binary NEXUS, and FASTA formatted SNP matrices