# sgcocaller sxo

```
  Usage:
      sgcocaller autophase [options] <BAM> <VCF> <barcodeFile> <out_prefix>
      sgcocaller phase [options] <BAM> <VCF> <barcodeFile> <out_prefix> 
      sgcocaller swphase [options] <gtMtxFile> <phasedSnpAnnotFile> <referenceVCF> <out_prefix> 
      sgcocaller sxo [options] <SNPPhaseFile> <phaseOutputPrefix> <barcodeFile> <out_prefix>
      sgcocaller xo [options] <BAM> <VCF> <barcodeFile> <out_prefix>
      

Arguments:

  <BAM> the read alignment file with records of single-cell DNA reads
  
  <VCF> the variant call file with records of SNPs

  <barcodeFile> the text file containing the list of cell barcodes

  <out_prefix>  the prefix of output files

  <out_vcf> the output vcf aftering phasing blocks in hapfile
  
  <gtMtxFile> the output gtMtx.mtx file from running sgcocaller phase

  <phasedSnpAnnotFile>  the output phased_snpAnnot.txt from running sgcocaller phase

Options:
  --chrom <chrom>  the selected chromsome (whole genome if not supplied,separate by comma if multiple chroms)
  --thetaREF <thetaREF>  the theta for the binomial distribution conditioning on hidden state being REF [default: 0.1]
  --thetaALT <thetaALT>  the theta for the binomial distribution conditioning on hidden state being ALT [default: 0.9]
  --cmPmb <cmPmb>  the average centiMorgan distances per megabases default 0.1 cm per Mb [default: 0.1]
  --notSortMtx  do not sort the output mtx. 
  -h --help  show help


  Examples
      ./sgcocaller sxo snp_phase.txt phaseOutputPrefix barcodeFile.tsv ./percell/ccsnp
```

This module implements the same hidden Markov model as sgcocaller xo, but this is intended to work with the files generated from sgcocaller phase and sgcocaller swphase to avoid the parsing of BAM/VCF again.

Due to the implementation design, `sgcocaller sxo` can take a large amount of memory (e.g., ~ 15Gb for 3000 cells with 491k SNPs) but runs very fast (25 min). 

If the memory uage becomes an issue, we recommend users to use the `sgcocaller xo` module instead using the generated VCF with phased GT from sgcocaller phase/swphase. Note the `--phased` option should be supplied when running `sgcocaller xo` with VCF generated from `sgcocaller phase/swphase`.





