![](http://www.southgreen.fr/sites/southgreen.fr/themes/southgreen/logo.png)

***

### Description 

This page lists the softwares cited in this wiki.

### Date 
10/03/2017

***

## Summary

<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->

- [NGS preprocessing](#ngs-preprocessing)
- [Mapping](#mapping)
- [_sam_, _bam_ files manipulating](#sam-bam)
- [Variant calling](#variant-calling)
- [Vcf manipulating`](#vcf-parsing)
- [Viewer](#viewer)

<!-- /TOC -->

***

<a name="ngs-preprocessing"></a>
## NGS preprocessing



| [[fastqc | http://www.bioinformatics.babraham.ac.uk/projects/fastqc/ ]] | a quality control tool for high-throughput sequence data (Babraham Institute) and is developed in Java.  |
| :------------- | :------------- | 
| [[cutadapt | https://pypi.python.org/pypi/cutadapt]] | removes adapter sequences from next-generation sequencing data |

<a name="mapping"></a>
## Mapping

| [[ bwa | http://bio-bwa.sourceforge.net/ ]] | _bwa index_ <br /> _bwa aln_, _bwa sampe_ _bwa samse_ <br /> _bwa mem_ | a software package for mapping low-divergent sequences against a large reference genome, such as the human genome.  |
| :------------- | :------------- | :------------- |

<a name="sam-bam"></a>
## _sam_, _bam_ files manipulating

| Software Name | Included | Description |
| :------------- | :------------- | :------------- |
| [[ gatk | https://www.broadinstitute.org/gatk/ ]] | _RealignerTargetCreator_<br />_IndelRealigner_ | Genome Analysis Toolkit - A package to analyse next-generation re-sequencing data, primary focused on variant discovery and genotyping.  |  |
| [[ picardtools | http://broadinstitute.github.io/picard/ ]] | _createDictionary_ <br />_MarkDuplicates_<br /> _sortSam_| comprises Java-based command-line utilities that manipulate SAM files, and a Java API (SAM-JDK) for creating new programs that read and write SAM files.  |
| [[ samtools | http://samtools.sourceforge.net/ ]] | _samtools inde__<br /> _samtools view_<br \> _samtools flagstat_, _samtools idxstats_ |  provide various utilities for manipulating alignments in the SAM format, including sorting, merging, indexing and generating alignments in a per-position format.

<a name="variant-calling"></a>
## Variant calling

| Software Name | Included | Description |
| :------------- | :------------- | :------------- |
| [[ gatk | https://www.broadinstitute.org/gatk/ ]] | _unifiedGenotyper_ <br /> _haplotypeCaller_ | desc  |

<a name="vcf-parsing"></a>
## Vcf manipulating

| Software Name | Included | Description |
| :------------- | :------------- | :------------- |
| [[ gatk | https://www.broadinstitute.org/gatk/ ]] |  _SelectVariants_ <br/> _VariantFiltration_  | desc  |
| [[ vcftools | http://vcftools.sourceforge.net/ ]] |   | desc  |

<a name="viewer"></a>
## Viewer

| Software Name | Included | Description |
| :------------- | :------------- | :------------- |
| [[ igv | http://www.broadinstitute.org/igv/ ]] |   | _bam, vcf_ |
| [[ tablet | https://ics.hutton.ac.uk/tablet/ ]] |   | _bam, vcf_  |