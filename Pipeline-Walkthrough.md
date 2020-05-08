## ISSRseq_AssembleReference.sh

First we trim each set of paired reads to exclude reads with a GC content of less than 10% or greater than 90%. We then use a Kmer of 18, that can be shortened to 8 on read ends, to remove ISSR priming sequences and adapters used for library assembly. Reads are also trimmed by overlap and trimmed to the same length if an adapter or priming repeat was found in only one of the pair. 

We then use ABySS-pe to assemble the trimmed reads from the user-specified reference sample using a Kmer of 91.We then use BBDUK to trim the assembled reference in the same fashion as was used for read trimming,but with the GC content filter now set to 35% and 65% and with the addition of an entropy filter set at 0.85.

We then BLAST the trimmed and filtered contigs against more than 100 genomes of organisms that could be expected to commonly contaminant our samples using an evalue of 0.00001. Loci with evalues below this cutoff are excluded from our final reference, and are segregated into a separate contaminant loci fasta file.

