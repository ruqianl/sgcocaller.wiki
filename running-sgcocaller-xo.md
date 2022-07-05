# sgcocaller xo

```
  Usage:
      sgcocaller xo [options] <BAM> <VCF> <barcodeFile> <out_prefix>
      

Arguments:

  <BAM> the read alignment file with records of single-cell DNA reads
  
  <VCF> the variant call file with records of SNPs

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
  --thetaREF <thetaREF>  the theta for the binomial distribution conditioning on hidden state being REF [default: 0.1]
  --thetaALT <thetaALT>  the theta for the binomial distribution conditioning on hidden state being ALT [default: 0.9]
  --cmPmb <cmPmb>  the average centiMorgan distances per megabases default 0.1 cm per Mb [default: 0.1]
  --phased  the input VCF for calling crossovers contains the phased GT of heterozygous SNPs
  --notSortMtx  do not sort the output mtx. 
  -h --help  show help

  Examples
      ./sgcocaller xo --threads 4 possorted_bam.bam phased_hetSNPs.vcf.gz barcodeFile.tsv ./percell/ccsnp
```

This module implements a hidden Markov model that models the alternative allele reads, and total allele reads observed at each SNP site with a binomial emission model.

![](https://github.com/ruqianl/sgcocaller/blob/master/images/hmm.jpg)


## Input files

### BAM

The BAM file should contain DNA reads from all gametes that we would like to call crossovers for with each DNA read tagged with cell barcodes. The cell barcode tag is assumed as `CB`, however if other tags have been used they should supplied by the `--barcodeTag "Newbarcode"`

### Barcode file

A text file with only one column and it is the list of cell barcodes we are calling crossovers for.

### VCF 

`sgcocaller xo` can take hetSNPs in the format of VCF with GT field phased or not phased. 

- If the VCF file contains the phased haplotypes, which means that the GT field for each SNP has value of 0|1 or 1|0, then the `--phased` option should be supplied.
- If the gametes are from an individual in the F1 generation and the sequence of REF and ALT alleles in the supplied VCF are the two haplotypes of the individual, the `--phased` option should be left out.
 
## Tunning parameters

Since we are looking at the chromosomes in haploid gametes, at each SNP position, we expect to only observe the REF allele or ALT allele. We model the ALT allele counts using two binomial distributions each with a different success rate corresponding to the REF state (`--thetaREF`) or the ALT state (`--thetaALT`) at each SNP on each chromosome in each gamete.

Intuitively, it has a much higher chance of observed ALT alleles for an SNP with a true ALT state therefore `--thetaALT` is high ~0.9. On the other hand `--thetaREF` is low ~0.1

For datasets with sparse SNPs and low coverage, we find it helpful to set the `--thetaALT=0.8` and `--thetaREF=0.2` or  `--thetaALT=0.7` and `--thetaREF=0.3`. Then the model picks up larger crossover events and is more robust to noise.

Another parameter in the hidden Markov model is the transition probability.  `--cmPmb` represents the value of mean centiMorgan per megabase. The transition probability is configured to be dependent on the SNP's base pair distances (Hinch et al, _Science_ 2019). When the SNP is dense, we found the number of crossovers called is less likely to be changed by values of `--cmPmb`. For example, we simulated 100 cells (chromosome1 only) with 4 crossovers inserted. `--cmPmb` of 0.1 or 0.4 generated results with the same number of crossovers. It is because the information from the large number of SNPs on each chromosome is driving the state transitions (crossovers). We recommend setting this value to be smaller for less dense datasets so that the model is robust to errors/noise in the sparser datasets.


 
