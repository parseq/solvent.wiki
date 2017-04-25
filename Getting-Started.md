# Getting Started with Concentrate Genome Browser

Concentrate main goal is to present and filter genomic data elements grouped in tracks. Currently concentrate supports BED and VCF files as the sources of genetic variation and annotation data, we are working on GFF / GVF and BAM files support as well as support for databases as genomic data sources. 

Concentrate can be build and run as a standalone application that requires only Java 8 and web browser, or can be deployed to Java Servlet Container, e.g. Tomcat. Standalone version covers most common scenarious and we will describe standalone Concentrate usage throughout the guide.

## Installation

Java 8 or higher is nessesary to run Concentrate (we recommend [Oracle Java](https://java.com/ru/download/)). Please, refer to installation guide for the OS you use.

The simplest way to run Concentrate is to download standalone version binary from the latest [release](https://github.com/parseq/solvent/releases).

You can also build standalone version of Solvent from the source, please, refer to [README](https://github.com/parseq/solvent) for further details.

## Startup

Move to the folder with concentrate binary and start executable war file with Java:
```
java -jar concentrate-1.2.0-RELEASE.war
```
Concentrate should start on the port 8080. To connect to it open your favourite web browser and type in the address line:
```
http://localhost:8080/
```
Main Concentrate window should appear.

## Work with reference genomes

Concentrate is designed to be able to work with local as well as remote reference genomes. However, current release support remote references only. RESTful HTTP [web service](https://reference-explorer.mss.parseq.pro/refservice/api/0/references) is used to provide access to reference genome data. GUI version is also [available](https://reference-explorer.mss.parseq.pro/reference-explorer-service-web-client/#/home).

GRCh37 reference added for testing and evaluation, it will be used throughout this tutorial. If you are interested in work with other references, please, contact us by [email](mailto:a.g.bragin@gmail.com).

We are going to implement work with local references in upcoming releases.

## Default tracks

Two tracks are present by default and can be displayed with _Check data sources_ expandable list. Both represents reference genome structure. _Chromosomes_ represents reference genome contigs, _Reference_ represents primary reference sequence.

## BED

To view BED file data click _add_ button, choose BED file and select _BASIC_BED_ or _VARIANTS_BED_ file types. To simplify Concentrate evaluation we created test data for [BED](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3/archive/684e1286f052cc19da4cfb07bd48cdf9af5633fd.zip) and [VCF](https://gist.github.com/agbragin/a2bb66a56bb98c50fd82314112f0096c/archive/25a6e32e33043fc3394f3e68b21273517c09ea7d.zip) (see below) files. To use test files download and unpack corresponding archives. More on test data sets on [Test Data](https://github.com/parseq/solvent/wiki/Test-Data) page.

To test browser work with BED data and see feature-scale genome browsing in action create _BASIC_BED_ tracks for files  
_genes.bed_, _gene_regions.bed_, _target_regions.bed_, _quality_regions.bed_, and _VARIANTS_BED_ for _found_variants.bed_ file from [test dataset](https://gist.github.com/agbragin/cdfe3f3a5c87716158accc200b0677b3/archive/684e1286f052cc19da4cfb07bd48cdf9af5633fd.zip).

Turn tracks on and off by checking htem in data sources drop down list. Review behavior of bands from different tracks being combined with each other.

## Filters

Analysis of _found_variants.bed_ file is convinient for filter evaluation. To tune and apply filters open _FITERS_ menu and push _Filters_ button near track corresponding to _found_variants.bed_ file. Choose individual attributes filters can be applied to and combine them with AND, OR or XOR contextes. Push _Filter_ button to apply filter to selected track and review filtered objects.

Detailed filters operation guide will be available soon.

## VCF




