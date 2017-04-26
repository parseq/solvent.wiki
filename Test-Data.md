# Test data for Concentrate evaluation

Currently Concentrate works with BED and VCF files. GFF / GVF and BAM support coming soon.

_All test data should be analyzed with GRCh37.p13 reference genome!_

Test data files are packed in zip archive and shipped together with every [release distribution](https://github.com/parseq/solvent/releases).

## BED

BED (Browser Extensible Data) provides a way to define named bands. Numerous variants of BED format exist, see USCS site for detailed [description](https://genome.ucsc.edu/FAQ/FAQformat.html#format1). Concentrate supports BED files with arbitrary number of columns, but only fourth column is currently used as metadata source providing band's name.

### Test BED files

BED files were generated to emulate real-life hierarchy of attributes participating in target sequencing. BED provided represents artifical target sequencing panel for set of genes with target regions being located in exon sequences. Quality regions track represents results of emulated sequencing reaction being presented in QC terms. _BED file with found variants_ (see below) represents variants being discovered durin sequncing process.

* 3-column BED file
* Genes
* Gene regions
* Target regions
* Quality regions

### Test BED files with extended metadata

BED file with fixed metadata fields was created for testing purposes. To rewiew metadata and use it for filtering create trackj with the file provided using _VARIANTS_BED_ track type.

* BED file with found variants

## VCF

VCF (Variant Call Format) is _de facto_ standard of genetic variation data storage. The detailed [description](http://www.internationalgenome.org/wiki/Analysis/variant-call-format) and format [specifications](http://samtools.github.io/hts-specs/) can be found elsewhere.

VCF files contain extensive metadata that can be used for filtering. To review broad diversity of VCF files and their metadata both VCF files from variant callers and databases could be used.

### Variant caller generated VCF

We collected VCF files generated with the most popular variant callers.

* Freebayes
* GATK
* Isaak
* Samtools
* TVC
* Vardict

### Database VCF files

* 1000 Genomes
* Clinvar
* dbSNP