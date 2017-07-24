# Test data for Concentrate evaluation

Currently Concentrate works with BED and VCF files. GFF / GVF and BAM support coming soon.

_All test data should be analyzed with GRCh37.p13 reference genome!_

Test data files are packed in zip archive and shipped together with every [release distribution](https://github.com/parseq/solvent/releases).

Test data on [Concentrate demo stand](https://conc.apps.parseq.pro/) is located at `/demo_data`.

## BED

BED (Browser Extensible Data) provides a way to define named bands. Numerous variants of BED format exist, see USCS site for detailed [description](https://genome.ucsc.edu/FAQ/FAQformat.html#format1). Concentrate supports BED files with arbitrary number of columns, but only fourth column is currently used as metadata source providing band's name.

### Test BED files

BED files were generated to represent model case panel and number of variants with data on sequencing quality.

## VCF

VCF (Variant Call Format) is _de facto_ standard of genetic variation data storage. The detailed [description](http://www.internationalgenome.org/wiki/Analysis/variant-call-format) and format [specifications](http://samtools.github.io/hts-specs/) can be found elsewhere.

VCF files contain extensive metadata that can be used for filtering. To review broad diversity of VCF files and their metadata both VCF files from variant callers and databases could be used.