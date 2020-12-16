
## Introduction

The purpose of this script is to provide a guide to the simple population genetic analyses used in our manuscript "ISSRseq: an extensible, low-cost, and efficient method for reduced representation sequencing". More specifically result examples displayed here are from our analysis of the *C. striata* dataset. Packages utilized here are capable of of a large variety of analyses not presented in our work. Additionally, figures in this document were finalized in Adobe Illustrator for publication but can be edited to increase quality within R by the user. For basic scripts used to create figures please reference our full R script.   

## Package Install
Package for data processing from VCF file
```r
library(vcfR)
```

Packages for population genetic analyses (AMOVA, bootstrapping ect.)
```r
library(poppr); library(adegenet); library(ape); library(mmod); 
library(magrittr); library(hierfstat); library(pegas); library(qvalue)
```

Package for local adaptation analysis.
```r
library(pcadapt)
```

Package for admixture analysis
```r
library(LEA)
```

Packages for figures and plots
```r
library(ggplot2); library(plot3D); library(plotly); library(igraph);
library(RColorBrewer); library(grid); library(R.devices)
```

Package for Wes Anderson themed color palettes (Range 4-5 colors).  
Choices include: BottleRocket1, BottleRocket2, Rushmore1, Royal1, Royal2, Zissou1, Darjeeling1, Darjeeling2, Chevalier1,
FantasticFox1, Moonrise1, Moonrise2, Moonrise3, Cavalcanti1, GrandBudapest1, GrandBudapest2, IsleofDogs1, IsleofDogs2
```r
library(wesanderson)
```
## Importing and formatting datasets for analysis

1. Import GATK filtered VCF file.
```r
filtered_vcf <- read.vcfR("Striata_Filtered-0.2_24078.vcf")
```

2. VCF can be stored as different object types including genlight (binary SNPs), genid (allelic counts), and genclone (multilocus genotype for clonal populations).
```r
my_genlight <- vcfR2genlight(filtered_vcf)
my_genind <- vcfR2genind(filtered_vcf)
```

3. Import sample ID and population map.
```r
pop_data <- read.table("Striata_allsamples.txt", sep = "\t", header = FALSE)
```

4. Example of population sample file. V1 = Individual; V2 = Sampling locality; V3 = Region; V4 = Combination of V1, V2, and V3.
```r
head(pop_data)
```

```
       V1        V2                    V3                                   V4
1 103a_NM  Otero-NM var-vreelandii-SW-USA  103a_Otero-NM_var-vreelandii-SW-USA
2 103b_NM  Otero-NM var-vreelandii-SW-USA  103b_Otero-NM_var-vreelandii-SW-USA
3 103d_NM  Otero-NM var-vreelandii-SW-USA  103d_Otero-NM_var-vreelandii-SW-USA
4 103e_NM  Otero-NM var-vreelandii-SW-USA  103e_Otero-NM_var-vreelandii-SW-USA
5 110a_AZ Graham-AZ var-vreelandii-SW-USA 110a_Graham-AZ_var-vreelandii-SW-USA
6 110b_AZ Graham-AZ var-vreelandii-SW-USA 110b_Graham-AZ_var-vreelandii-SW-USA
```

5. Make sure to double check that the order of individuals between your population sample file and SNP matrix match.
```r
my_genlight@ind.names
```

```r
[1] "103a_NM"   "103b_NM"   "103d_NM"   "103e_NM"   "110a_AZ"   "110b_AZ"  
[7] "110c_AZ"   "112b_AZ"   "114a_UT"   "114b_UT"   "114c_UT"   "114d_UT"  
[13] "116a_UT"   "116b_UT"   "116c_UT"   "116d_UT"   "116e_UT"   "120a_UT"  
[19] "120b_UT"   "120c_UT"   "120d_UT"   "120e_UT"   "135a_WY"   "135b_WY"  
[25] "135c_WY"   "135d_WY"   "13b_OR"    "13c_OR"    "163a_CO"   "163b_CO"  
[31] "163c_CO"   "163d_CO"   "163e_CO"   "177_4_ID"  "177_5_ID"  "177a_ID"  
[37] "177b_ID"   "187_1_MT"  "187_2_MT"  "187_3_MT"  "187_4_MT"  "187_5_MT" 
[43] "219b_BC"   "219c_BC"   "242a_CA"   "242b_CA"   "242c_CA"   "242d_CA"  
[49] "242e_CA"   "246b_CA"   "246f_CA"   "246g_CA"   "253a_CA"   "253b_CA"  
[55] "253c_CA"   "253d_CA"   "253e_CA"   "29a_OR"    "29b_OR"    "312a_CA"  
[61] "312b_CA"   "312c_CA"   "350a_OR"   "350b_OR"   "374c_CA"   "374d_CA"  
[67] "374e_CA"   "374f_CA"   "374g_CA"   "39a_WA"    "39b_WA"    "427a_CA"  
[73] "427b_CA"   "428b_CA"   "432a_CA"   "432b_CA"   "432c_CA"   "432d_CA"  
[79] "48a_WA"    "48b_WA"    "9a_CA"     "HeshA_Man" "HeshB_Man"
```

6. Set the ploidy of your individuals and assign the population groups you want to use for PCA. Here we have used *C. striata* region from the population sample file.
```r
ploidy(my_genlight) <- 2; 
ploidy(my_genind) <- 2;
pop(my_genlight) <- pop_data$V3;
pop(my_genind) <- pop_data$V3
```

7. Next assign strata to your SNP matrix for use in building hierarchies in AMOVA. 
```r
samplingstrata <- as.data.frame(pop_data$V4);
strata(my_genlight) <- samplingstrata;
strata(my_genind) <- samplingstrata;
splitStrata(my_genlight) <- ~Individual/Locality/Region;
splitStrata(my_genind) <- ~Individual/Locality/Region
```

8. Finally, you can create datasets from your genlight and genind objects that are helpful in analyzing clonal populations.
```r
my_snpclone <- poppr::as.snpclone(my_genlight)
my_genclone <- poppr::as.genclone(my_genind)
```
## Analysis of molecular variance with the poppr package
For more information about the poppr package: https://grunwaldlab.github.io/poppr/reference/poppr-package.html

AMOVA with hierarchy of Sampling locality within Region
```r
striata_AMOVA <- poppr.amova(my_genclone, ~Region/Locality, within = TRUE)
```

```r
striata_AMOVA$results
```

Variable | Df | Sum Sq | Mean Sq
-------- | -- | ------ | -------
Between Region | 4 | 8763.021 | 2190.7552
Between samples Within Region | 20 | 4134.197 | 206.7099
Within samples | 58 | 7515.664 | 129.5804
Total | 82 | 20412.882 | 248.9376

```r
striata_AMOVA$componentsofcovariance
```

Variable | Sigma | %
-------- | ----- | -
Variations Between Region | 127.11637 | 45.339551
Variations Between samples Within Region | 23.66852 | 8.442028
Variations Within samples | 129.58042 | 46.218420
Total variations | 280.36531 | 100.000000 

```r
striata_AMOVA$statphi
```
 Variable | Phi
 -------- | ---
Phi-samples-total | 0.5378158
Phi-samples-Region | 0.1544449
Phi-Region-total | 0.4533955

Permutational significance test for AMOVA

```r
striatasignif <- randtest(striata_AMOVA, nrepet = 999)
```

```r
class: krandtest lightkrandtest 
Monte-Carlo tests
Call: randtest.amova(xtest = striata_AMOVA, nrepet = 999)

Number of tests:   3 

Adjustment method for multiple comparisons:   none 
Permutation number:   999 
                        Test       Obs   Std.Obs   Alter Pvalue
1  Variations within samples 129.58042 -18.82995    less  0.001
2 Variations between samples  23.66852  12.40367 greater  0.001
3  Variations between Region 127.11637  11.27614 greater  0.001
```

```r
plot(striatasignif)
```

![](https://github.com/btsinn/ISSRseq/blob/master/misc/photos/Striata_RegionAMOVA.png)

## Population statistics and pairwise Fst with hierfstat package

Convert genind objects from adegenet into a hierfstat data and calculate population statistics. Here we have used Region as our defined population.
```r
my_genindFst <- genind2hierfstat(my_genind);
basicstat <- basic.stats(my_genindFst, diploid = TRUE, digits = 4)
```

```r
basicstat$overall
```

Ho | Hs | Ht | Dst | Htp | Dstp | Fst | Fstp | Fis | Dest
-- | -- | -- | --- | --- | ---- | --- | ---- | --- | ----
0.0829 | 0.0968 | 0.1178 | 0.0210 | 0.1252 | 0.0284 | 0.1783 | 0.2269 | 0.1442 | 0.0315

Calculate pairwise Fst with method options: "Dch","Da","Ds","Fst","Dm","Dr","Cp", "WC84, "Nei87", or "X2"

```r
pairwiseFst<-genet.dist(my_genind, method = "WC84")
```

```r
                      var-vreelandii-SW-USA var-striata-N-USA Sierra-Nevada
var-striata-N-USA                 0.2906625                                
Sierra-Nevada                     0.2351047         0.2105001              
Coast-Ranges-Cascades             0.2721938         0.2324030     0.0811746
```

## Discriminant Analysis of Principle Components (DAPC) with ADEgenet package

For more information about DAPC in the ADEgenet package: https://adegenet.r-forge.r-project.org/files/tutorial-dapc.pdf

Before starting analysis determine an appropriate number of axes and clusters.

```r
grp <- find.clusters(my_snpclone, max.n.clust = 40)
```

Run DAPC to determine membership probabilities.
```r
vcf_dapc <- dapc(my_snpclone, n.pca = 4, n.da = 5)
```

Create a dot plot of DAPC results

```r
scatter(vcf_dapc, col = wes_palette(n = 4, name = "Moonrise2"), xax = 1, yax = 3, cex = 2, scree.da=FALSE, legend = TRUE, grp = my_snpclone@pop)
```

![](https://github.com/btsinn/ISSRseq/blob/master/misc/photos/Striata_DAPCdotplotAxis13.png)

Create a component plot of membership probabilities (current figure displays every other individual in dataset).

```r
barplot(t(DPACmatrix[,1:4]), col = wes_palette(n = 4, name = "Moonrise2"), border = NA, space = 0,
        ylab = "Membership probability", name = DPACmatrix$individual, las=2, legend = TRUE, cex.axis = 0.5, cex.names = 0.3)
```

![](https://github.com/btsinn/ISSRseq/blob/master/misc/photos/Striata_DPACbarplot.png)

## Outlier loci detection analysis with the PCAdapt package

For more information about outlier detection in the PCAdapt package: https://mran.microsoft.com/snapshot/2016-11-29/web/packages/pcadapt/vignettes/pcadapt.html

Data is analyzed in this package directly from the vcf files.
```r
pcadapt_input <- read.pcadapt(input = "Striata_Filtered-0.2_24078.vcf", type = c("vcf"))
```

Determine number of axes appropriate for analysis. Here we have chosen 4.
```r
x <- pcadapt(input = pcadapt_input, K = 20)
```

```r
plot(x, option = "screeplot")
```

![](https://github.com/btsinn/ISSRseq/blob/master/misc/photos/Striata_Screeplot.png)

Run PCAdapt analysis and create manhattan plot from results. We are interested in the Region population group in this analysis.
```r
pcadapt_result <- pcadapt(pcadapt_input, K = 4, LD.clumping = list(size = 200, thr = 0.1))
```

```r
plot(pcadapt_result, option = "manhattan")
```

![](https://github.com/btsinn/ISSRseq/blob/master/misc/photos/Striata_Manhattan.png)

The Y-axis in the Manhattan plot figure represents the variant position in the VCF file. To extract positions that are significant (which can then be cross referenced to VCF file to identify specific outlier loci) the r package 'qvalue' can be used and outliers can be extracted from dataset.

```r
qval <- qvalue(pcadapt_result$pvalues)$qvalues;
alpha <- 0.05;
outliers <- which(qval < alpha)
```

```
outliers
```

```
[1]    49    63   223   224   238   239   302   348   380   434   456   516   518   523   546   563
[17]   581   685   688   701   768   769   801   865  1041  1044  1053  1056  1058  1062  1100  1116
[33]  1174  1220  1267  1364  1398  1466  1484  1493  1537  1642  1651  1669  1725  1776  1857  1859
[49]  1881  1949  2031  2061  2077  2086  2142  2211  2264  2271  2345  2493  2606  2668  2697  2717
[65]  2747  2768  2774  2854  2858  2978  2980  3087  3126  3151  3222  3223  3251  3295  3372  3375
[81]  3408  3464  3466  3467  3611  3625  3670  3689  3710  3768  3907  3908  3947  3951  3952  3955
[97]  3957  4051  4052  4060  4131  4156  4256  4262  4276  4398  4485  4488  4548  4574  4603  4604
[113]  4607  4608  4735  4740  4742  4828  4860  4906  4915  4917  4946  4980  5039  5062  5065  5155
[129]  5176  5273  5367  5426  5451  5453  5532  5547  5572  5684  5725  5742  5763  5794  5812  5907
[145]  5942  5964  5970  5988  6026  6070  6084  6100  6101  6165  6231  6243  6266  6271  6323  6326
[161]  6331  6352  6421  6560  6577  6651  6655  6679  6680  6705  6717  6781  6782  6822  6839  6919
```