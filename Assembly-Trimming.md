Assembly of trimmed reads results in contigs that are themselves trimmed. Currently, this final assembly is length filtered to a desired minimum locus length, and is trimmed using the ISSR priming sequences (repeats), a GC content minimum of 0.35 and a maximum of 0.65, and a minimum entropy threshold of 0.85. 

The comparison below shows the result of using a minimum locus length of 250 bp. Notice that the number of loci below 250 bp is larger than the number equal to or longer than this cutoff. I recommend that we test keeping loci as short as 100 bp.

Raw Assembly output from Abyss:

`bsinn@ginger:/nvme/bsinn/ISSRseq_dev$ bbstats.sh 90sim_contamfilterwithhuman_2020_05_05_09_33/reference/reference-contigs.fa`

A       C       G       T       N       IUPAC   Other   GC      GC_stdev  
0.2903  0.2109  0.2153  0.2834  0.0000  0.0000  0.0000  0.4263  0.0891  
  
Main genome contig total:               28880   
Main genome contig sequence total:      5.764 MB        0.000% gap  
Main genome contig N/L50:               8063/214  
Main genome contig N/L90:               22893/97  
Max contig length:                      2.333 KB  

Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                 28,880          28,880       5,764,215       5,764,215   100.00%
     50                 28,880          28,880       5,764,215       5,764,215   100.00%
    100                 22,047          22,047       5,129,613       5,129,613   100.00%
    250                  4,768           4,768       2,142,211       2,142,211   100.00%
    500                  1,245           1,245         953,152         953,152   100.00%
   1 KB                    193             193         260,835         260,835   100.00%

Minimum of 250 bp loci, then retrimmed:
  
A       C       G       T       N       IUPAC   Other   GC      GC_stdev  
0.2768  0.2264  0.2244  0.2724  0.0000  0.0000  0.0000  0.4508  0.0932  

Main genome contig total:               3822  
Main genome contig sequence total:      1.689 MB        0.000% gap   
Main genome contig N/L50:               1220/451   
Main genome contig N/L90:               3189/276   
Max contig length:                      2.256 KB   

Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                  3,822           3,822       1,689,408       1,689,408   100.00%
    100                  3,822           3,822       1,689,408       1,689,408   100.00%
    250                  3,822           3,822       1,689,408       1,689,408   100.00%
    500                    959             959         721,964         721,964   100.00%
   1 KB                    136             136         182,250         182,250   100.00%


Final assembly, entropy above 0.85, and re-trimmed:  

A       C       G       T       N       IUPAC   Other   GC      GC_stdev   
0.2768  0.2264  0.2244  0.2724  0.0000  0.0000  0.0000  0.4508  0.0932  

Main genome contig total:               3822  
Main genome contig sequence total:      1.689 MB        0.000% gap  
Main genome contig N/L50:               1220/451   
Main genome contig N/L90:               3189/276  
Max contig length:                      2.256 KB  


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                  3,822           3,822       1,689,408       1,689,408   100.00%
    100                  3,822           3,822       1,689,408       1,689,408   100.00%
    250                  3,822           3,822       1,689,408       1,689,408   100.00%
    500                    959             959         721,964         721,964   100.00%
   1 KB                    136             136         182,250         182,250   100.00%


Final assembly after filtering of possible contaminants:

A       C       G       T       N       IUPAC   Other   GC      GC_stdev  
0.2645  0.2388  0.2352  0.2615  0.0000  0.0000  0.0000  0.4740  0.0792  

Main genome contig total:               2945  
Main genome contig sequence total:      1.327 MB        0.000% gap  
Main genome contig N/L50:               924/462  
Main genome contig N/L90:               2450/277  
Max contig length:                      2.246 KB  
Number of scaffolds > 50 KB:            0  
% main genome in scaffolds > 50 KB:     0.00%  


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                  2,945           2,945       1,327,092       1,327,092   100.00%
    100                  2,945           2,945       1,327,092       1,327,092   100.00%
    250                  2,945           2,945       1,327,092       1,327,092   100.00%
    500                    768             768         589,448         589,448   100.00%
   1 KB                    117             117         158,791         158,791   100.00%

