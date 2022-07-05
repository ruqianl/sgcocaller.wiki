# sgcocaller phase 


```
Usage:
      sgcocaller phase [options] <BAM> <VCF> <barcodeFile> <out_prefix>
 
Arguments:

  <BAM> the read alignment file with records of single-cell DNA reads

  <VCF> the variant call file with records of unphased hetSNPs 

  <barcodeFile> the text file containing the list of cell barcodes

  <out_prefix>  the prefix of output files

Options:
  -t --threads <threads>  number of BAM decompression threads [default: 4]
  --barcodeTag <barcodeTag>  the cell barcode tag in BAM [default: CB]
  --minMAPQ <mapq>  Minimum MAPQ for read filtering [default: 20]
  --baseq <baseq>  base quality threshold for a base to be used for counting [default: 13]
  --chrom <chrom>  the selected chromsome (whole genome if not supplied,separate by comma if multiple chroms)
  --minDP <minDP>  the minimum DP for a SNP to be included in the output file [default: 1]
  --maxDP <maxDP>  the maximum DP for a SNP to be included in the output file [default: 5]
  --maxTotalDP <maxTotalDP>  the maximum DP across all barcodes for a SNP to be included in the output file [default: 25]
  --minTotalDP <minTotalDP>  the minimum DP across all barcodes for a SNP to be included in the output file [default: 10]
  --minSNPdepth <minSNPdepth>  the minimum depth of cell coverage for a SNP to be includes in generated genotype matrix file [default: 1]
  --outvcf  generate the output in vcf format
  --templateCell <templateCell>  the cell's genotype to be used a template cell, as the cell's index (0-starting) in the barcode file, default as not supplied [default: -1]
  --maxDissim <maxDissim>  the maximum dissimilarity for a pair of cell to be selected as potential template cells due to not having crossovers in either cell [default: 0.0099]
  --maxExpand <maxExpand>  the maximum number of iterations to look for locally coexisting positions for inferring missing SNPs in template haplotype sequence [default: 1000]
  --posteriorProbMin <posteriorProbMin>  the min posterior probability when inferring missing SNPs [default: 0.99]
  -h --help  show help


  Examples
      ./sgcocaller phase --threads 4 --barcodeTag CB --chrom 'chr1' --minDP 2 possorted_bam hetSNPs.vcf.gz barcodeFile.txt outdir/path/withPrefix_ 
```

## Methods 

<img src=https://github.com/ruqianl/sgcocaller/blob/master/images/wiki_sgphase-method.png alt="sgphase-methods" width="50%"/>



To phase the list of hetSNPs, we use the SNP linkage information in the sequenced gametes. To increase efficiency, we don't start from scratch but we find a template cell and use its genotype sequence as the template haplotype. For example, the highlighted cell3 in the table above is chosen as a template cell.


When phasing each chromosome, the template cell identification aims to find a chromosome that has not inherited any crossovers thus the genotype sequence on the template chromosome represents one haplotype sequence of the diploid individual.  It may not work for every case. It can be difficult for meiosis with increased crossovers (eg. human eggs). We provide an R script (https://github.com/ruqianl/sgcocaller/blob/master/plotDiagnosticHap.R) that plots the template cell's haplotype (after inferring missing SNPs in the template) and the genotypes of another ten cells coloured by matching with the template allele or not. The example plot below show that a switch error exists in the inferred haplotype and sgcocaller swphase is needed.

<img src=https://github.com/ruqianl/sgcocaller/blob/master/images/saveCellHapWithSwitch.png alt="sgphase-methods" width="50%"/>


## Tunning parameters

Most of the options listed above are self-explanatory. From our experience of analyzing different datasets here is some advice:
- --minDP, --maxDP, are per SNP per cell measures. --minDP of 1 means the SNP is kept in the cell as long as one read is observed. --minTotalDP, --maxTotalDP are per SNP measures but summed across all cells.  You would need to increase --maxTotalDP if a lot of cells are being analyzed.

- --minSNPdepth is a threshold. It is the required number of cells in which a SNP must be observed to be kept in the analysis. Increasing the threshold will reduce the number of processed and phased SNPs in the end.

- --maxDissim the maximum dissimilarity for a pair of cells to be selected as potential template cells due to not having crossovers in either cell. We recommend using a small value for this option to increase the chance of the chosen template cell truly has not inherited crossovers. For noisier datasets this value can be relaxed, for example to 0.01 

- --maxExpand It controls the maximum steps to take when trying to find co-existing SNPs in the support gamete and the tempalte haplotype for determining the linkage types of the missing SNP with the haplotype template. For sparser datasets, this can be increased, for example,2,000 to 3000. Larger values will increase potentially the number of phased SNPs but we still would like to keep the inferring of missing SNPs only using the "nearby" SNPs in the supporting cells , so we don't suggest setting this to too big.

 
- --posteriorProbMin It controls how much "evidence" is required from the supporting cells when inferring missing SNPs in the template haplotype. There are two linkage types by the supporting cells, for example in the table above, for each missing in template cell3, the other cells provide linkage information that either puts 1 or 2 in the current sequence of haplotype in cell 3. With an error rate of 0.1, if only 3 cells provide linkage information, a posteriorProbMin of 0.9 can correspond to 1) only one cell provides such linkage support and no other cells supporting the alternative linkage; 2) Or two cells provide such linkage support and one cell provides support for the alternative linkage.





