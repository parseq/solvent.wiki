# Test data for Concentrate evaluation

Currently Concentrate works with BED and VCF files. GFF / GVF and BAM support coming soon.

_All test data should be analyzed with GRCh37.p13 reference genome!_

## BED

BED (Browser Extensible Data) provides a way to define named bands. Numerous variants of BED format exist, see USCS site for detailed [description](https://genome.ucsc.edu/FAQ/FAQformat.html#format1). Concentrate supports BED files with arbitrary number of columns, but only fourth column is currently used as metadata source providing band's name.

### Test BED files

BED files were generated to emulate real-life hierarchy of attributes participating in target sequencing. BED provided represents artifical target sequencing panel for set of genes with target regions being located in exon sequences. Quality regions track represents results of emulated sequencing reaction being presented in QC terms. _BED file with found variants_ (see below) represents variants being discovered durin sequncing process.

All BED files listed could be downloaded in batch using the [link](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3/archive/684e1286f052cc19da4cfb07bd48cdf9af5633fd.zip).

* [3-column BED file](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-3-column-bed)
* [Genes](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-genes-bed)
* [Gene regions](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-gene_regions-bed)
* [Target regions](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-target_regions-bed)
* [Quality regions](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-quality_regions-bed)

### Test BED files with extended metadata

BED file with fixed metadata fields was created for testing purposes. To rewiew metadata and use it for filtering create trackj with the file provided using _VARIANTS_BED_ track type.

* [BED file with found variants](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3#file-found_variants-bed)

## VCF

VCF (Variant Call Format) is _de facto_ standard of genetic variation data storage. The detailed [description](http://www.internationalgenome.org/wiki/Analysis/variant-call-format) and format [specifications](http://samtools.github.io/hts-specs/) can be found elsewhere.

VCF files contain extensive metadata that can be used for filtering. To review broad diversity of VCF files and their metadata both VCF files from variant callers and databases could be used.

All VCF files listed could be downloaded in batch using the [link](https://gist.github.com/agbragin/a2bb66a56bb98c50fd82314112f0096c/archive/25a6e32e33043fc3394f3e68b21273517c09ea7d.zip).

### Variant caller generated VCF

We collected VCF files generated with the most popular variant callers.

* [Freebayes](https://gist.github.com/agbragin/a2bb66a56bb98c50fd82314112f0096c#file-freebayes-vcf)
* [GATK](https://gist.github.com/agbragin/a2bb66a56bb98c50fd82314112f0096c#file-gatk-vcf)
* [Isaak](https://gist.github.com/agbragin/a2bb66a56bb98c50fd82314112f0096c#file-isaac-vcf)
* [Samtools](https://gist.github.com/agbragin/a2bb66a56bb98c50fd82314112f0096c#file-samtools-vcf)
* [TVC](https://gist.github.com/agbragin/a2bb66a56bb98c50fd82314112f0096c#file-tvc-vcf)
* [Vardict](https://gist.github.com/agbragin/a2bb66a56bb98c50fd82314112f0096c#file-vardict-vcf)

### Database VCF files

* [1000 Genomes](https://gist.github.com/agbragin/a2bb66a56bb98c50fd82314112f0096c#file-1000genomes-vcf)
* [Clinvar](https://gist.github.com/agbragin/a2bb66a56bb98c50fd82314112f0096c#file-clinvar-vcf)
* [dbSNP](https://gist.github.com/agbragin/a2bb66a56bb98c50fd82314112f0096c#file-dbsnp-vcf)