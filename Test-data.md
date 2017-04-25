# Test data for Concentrate evaluation

Currently Concentrate works with BED and VCF files. GFF / GVF and BAM support coming soon.

## BED

BED (Browser Extensible Data) provides a way to define named bands. Numerous variants of BED format exist, see USCS site for detailed [description](https://genome.ucsc.edu/FAQ/FAQformat.html#format1). Concentrate supports BED files with arbitrary number of columns, but only fourth column is currently used as metadata source providing band's name.

### Test BED files

BED files were generated to emulate real-life hierarchy of attributes participating in target sequencing. BED provided represents artifical target sequencing panel for set of genes with target regions being located in exon sequences. Quality regions track represents results of emulated sequencing reaction being presented in QC terms. _BED file with found variants_ (see below) represents variants being discovered durin sequncing process.

* [3-column BED file](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-3-column-bed)
* [Genes](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-genes-bed)
* [Gene regions](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-gene_regions-bed)
* [Target regions](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-target_regions-bed)
* [Quality regions](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-quality_regions-bed)

### Test BED files with extended metadata

BED file with fixed metadata fields was created for testing purposes. To rewiew metadata and use it for filtering create trackj with the file provided using _VARIANTS_BED_ track type.

* [BED file with found variants](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-found_variants-bed)