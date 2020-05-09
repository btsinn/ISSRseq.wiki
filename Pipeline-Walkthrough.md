## ISSRseq_AssembleReference.sh

First we trim each set of paired reads to exclude reads with a GC content of less than 10% or greater than 90%. We then use a Kmer of 18, that can be shortened to 8 on read ends, to remove ISSR priming sequences and adapters used for library assembly. Reads are also trimmed by overlap and trimmed to the same length if an adapter or priming repeat was found in only one of the pair. 

We then use ABySS-pe to assemble the trimmed reads from the user-specified reference sample using a Kmer of 91. We then use BBDUK to trim the assembled reference in the same fashion as was used for read trimming,but with the GC content filter now set to 35% and 65% and with the addition of an entropy filter set at 0.85.

We then BLAST the trimmed and filtered contigs against more than 100 genomes of organisms that could be expected to commonly contaminant our plant samples, using an evalue of 0.00001. Loci with evalues below this cutoff are excluded from our final reference, and are segregated into a separate contaminant loci fasta file, in case the user wants to further explore the origins of these reads.

## ISSRseq_CreateBAMs.sh

We first use the Picard tool CreateSequenceDictionary to to create a sequence dictionary of our reference assembled using ISSRseq_AssembleReference.sh. Then, we map the previously trimmed reads from each sample to the reference sequence using BBMAP, and outputting the results in coordinate-sorted SAM files. Samtools is then used to convert our sorted SAM files to BAM format. The Picard tools MarkDuplicates and BuildBamIndex then mark read duplicates arising from PCR, library preparation, or optical artifacts in each sorted BAM and rebuild its index file. 

## ISSRseq_AnalyzeBAMs.sh

First, we apply the reference confidence model of GATK4 using HaplotypeCaller, with linked de bruijn graph mode enabled. We use the GVCF feature of HaplotypeCaller to generate a GVCF file per sample. HaplotypeCaller identifies regions in our BAM files that likely contain haplotypes, and realigns reads in these regions prior to calculating genotype likelihoods and emitting calls of indel and SNP variants. All GVCF files created are then merged into a single file using CombineGVCFs, and this file is then used by GenotypeGVCFs to conduct joint genotyping on all input samples, and output in VCF format. The VCF file of jointly scored variants is then input into SelectVariants, where we invoke the GAKT best practices hard filter recommendations. Filtered variants for downstream analyses are then output to a file named filtered_variants.vcf in the variants directory.

