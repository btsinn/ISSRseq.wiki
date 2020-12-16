The ISSRseq pipeline depends on multiple programs, which the user will need to properly install and be sure to include in their system path. 

We do not supply an installation script or support for these programs, each of which is well documented by its own developer. 

The user can execute any of the supplied BASH scripts.

## Pipeline Dependencies: 

_Tested on Ubuntu Linux 16.04 and 18.04 LTS -- no other OS tested._

abyss-PE ([version 2.2.4](https://github.com/bcgsc/abyss/releases/tag/2.2.4))  
samtools  (1.7 -- `apt-get install samtools`)  
picard tools ([version 2.22.8](https://github.com/broadinstitute/picard/releases/tag/2.22.8))  
GATK  ([version 4.1.8.0](https://github.com/broadinstitute/gatk/releases/tag/4.1.8.0))  
vcf2phylip  (2.1 -- python script from git)  
vcftools  (0.1.17 -- compiled from git)  
pigz (2.4-1 -- aptitude)  
zsh (5.4.2-3ubuntu3.1 -- aptitude)  
BBMap and BBDUK ([38.51](https://sourceforge.net/projects/bbmap/files/BBMap_38.51.tar.gz/download))

### The following packages are required to conduct population genomic analyses using the supplied R script:  
vcfR   
poppr   
ape   
RColorBrewer   
igraph   
ggplot2  
reshape2  
LEA  
netview  
networkD3   
radiator  
parallel  
pcadapt  
qvalue  