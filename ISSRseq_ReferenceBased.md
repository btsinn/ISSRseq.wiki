## Overview


## Before you start

1. Copy your reads to a new directory. Decompress your reads. Ensure that this directory only contains your reads.

2. Rename forward and reverse reads using the following convention:  

   sample1_R1.fastq  
   sample1_R2.fastq  

3.  Create a plain text file listing the read file prefix used for each sample, one per line. Leave a blank line at the bottom of the file. For example:  
  
    sample1  
    sample2  
    etc ...  

4. A reference assembly in FASTA format. Exclude organellar contigs.

Do not save the samples file in the read directory.

## Usage  

For a copy of the guide below at the prompt, simply execute: `ISSRseq_ReferenceBased.sh help`

Each of the flags below are required, and **each is a capital letter**.  
## Usage