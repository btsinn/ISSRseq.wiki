The ISSRseq pipeline depends on multiple programs, which the user will need to properly install and be sure to include in their system path. 

We do not supply an installation script or support for these programs, each of which is well documented by its own developer. 

Once the 

## Dependencies (version and installation used for development): 

_Tested on Ubuntu Linux 16.04 and 18.04 LTS -- no other OS tested._

abyss-PE  (-- compiled from git with the following flags: --with-boost=/usr/local/include CPPFLAGS=-I/usr/local/include --enable-maxk=160 --with-sqlite=opt/sqlite3)  

libboost-all-dev (1.65 -- aptitude)
openmpi-common (2.1.1-8 -- aptitude)  
google sparsehash ( -- compiled from git)  
samtools  (1.7 -- aptitude)  
picard tools ( -- compiled from git)  
GATK  (4.1.6.0 -- compiled from git)  
vcf2phylip  (2.1 -- python script from git)  
vcftools  (0.1.17 -- compiled from git)  
plink (1.07 -- binary from git)  
pigz (2.4-1 -- aptitude)  
zsh (5.4.2-3ubuntu3.1 -- aptitude)  
bbmap and bbduk (38.51 -- available via: https://sourceforge.net/projects/bbmap/files/BBMap_38.51.tar.gz/download) 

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