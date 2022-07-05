# sgcocaller swphase

```

  Usage:
      sgcocaller swphase [options] <gtMtxFile> <phasedSnpAnnotFile> <referenceVCF> <out_prefix> 

Arguments:

  <gtMtxFile>  the output gtMtx.mtx file from running sgcocaller phase

  <phasedSnpAnnotFile>  the output phased_snpAnnot.txt from running sgcocaller phase

  <referenceVCF> the original list of unphased hetSNPs.vcf

  <out_prefix>  the prefix of output files


Options:
  --chrom <chrom>  the selected chromsome (whole genome if not supplied,separate by comma if multiple chroms)
  --lookBeyondSnps <lookBeyondSnps>  the number of local SNPs to use when finding switch positions [default: 25]
  --minSwitchScore <minSwitchScore>  the minimum switch score for a site to be identified as having a switch error in the inferred haplotype  [default: 50.0]
  --minPositiveSwitchScores <minPositiveSwitchScores>  the min number of continuing SNPs with positive switch scores to do switch error correction [default: 8]  
  --binSize <binSize>  the size of SNP bins for scanning swith errors, users are recommended to increase this option when SNP density is high. [default: 2000]
  --stepSize <stepSize>  the move step size used in combination with --binSize. [default: 200]
  --dissimThresh <dissimThresh>  the threshold used on the allele concordance ratio for determining if a SNP bin contains a crossover. [default: 0.0099]
  --maxUseNcells <maxUseNcells>  the number of cells to use for calculating switch scores. All cells are used if not set
  -h --help  show help


  Examples
      ./sgcocaller swphase chr1_gtMtx.mtx chr1_snp_phased.txt unphaseSNP.vcf swphase/chr1_



```

## Methods 

The phased haplotypes from `sgcocaller phase` may contain switch errors and need to be corrected as shown [before](https://github.com/ruqianl/sgcocaller/wiki/running-sgcocaller-phase#sgcocaller-phase)

`sgcocaller swphase` does not calculate a switch score for every SNP in the list of phased hetSNPs. It first scans the chromosome and locates the SNP bins that contains the switch position. 

![](https://github.com/ruqianl/sgcocaller/blob/master/images/Swphase%20scanning%20method%2010June2022.gif)

For SNPs in the identified bins, `sgcocaller swphase` calculates a switch score for identifying switch positions. 

## Tunning parameters

### SNP bin with a high risk of containing switch scores

The parameters that affect the high-risk SNP bin identification include:
- --binSize and the stepSize. They refer to the size of each bin and the moving distances between consecutive bins. Some overlap is recommeneded in case the switch point is exactly at the edge of the bin.
- --dissimThresh To determine whether a SNP bin has a high risk of containing a switch point, each cell' haplotype sequence in the bin is compared with the phased haplotype. A high concordance or low concordance (such as 0.99 or 0.01) both mean that the cell does not have crossover according to the inferred haplotype. A median concordance such as 0.5 means the cell has a crossover in the middle of the SNP bin according to the inferred haplotype. The dissimilarity of each cell's haplotype sequence for SNPs in the bin is the value of `min(concordance, 1 - concordance)`, where concordance is the proportion of matched SNP positions out of the total number of SNP positions compared. Reducing this threshold to be more careful and identified more bins as high-risk bins. We find 0.1 works on our tested datasets.

### Calculate switch scores

- --lookBeyondSnps the number of local SNPs to use when finding switch positions. Roughly, sgcocaller locates the nearest coexisting N snps (N = lookBeyondSnps) on both sides of the SNP under test. We set the default value as 25.
- --minSwitchScore <minSwitchScore>  the minimum switch score for a site to be identified as having a switch error in the inferred haplotype. For a dataset with 200 or more gametes, we observe the switch scores for the switch points are commonly in the thousands (>1,000).
 
- --minPositiveSwitchScores <minPositiveSwitchScores>  the min number of continuing SNPs with positive switch scores to determine if a switch point has been found. For genuine switch points, the switch scores of nearby SNPs are positive and the peak of the switch score is at the switch position.

- --maxUseNcells  When calculating switch scores for each SNP in the high risk SNP bins, it is not necessary to use all cells available when the number of cells is high (i.e. >500). This value can be used for choosing how many cells to use.


<img src=https://github.com/ruqianl/sgcocaller/blob/master/images/findSwitchSpot.png alt="swphase-switch-scores" width="50%"/>

