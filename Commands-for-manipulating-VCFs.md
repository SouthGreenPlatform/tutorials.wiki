![](http://www.southgreen.fr/sites/southgreen.fr/themes/southgreen/logo.png)

***

### Description 

This page describes a some tools to manipulate and extract easily informations from _vcf_ file.  

We need, in this tutorial:
* vcf file
* a reference file used for the mapping step.

### Author(s)

| Authors  | Christine Tranchant-Dubreuil  | 
| :------------- | :------------- |
| Research Unit | UMR DIADE   |  
| Institut | <img src="https://www.ird.fr/extension/ird/design/ird/images/picto/logo_ird.png" width=20%>  |

### Keywords 
 gatk, vcftools

### Files format
vcf

### Date 
07/03/2017

***

## Summary

<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->

- [How to quickly extract list of samples from a vcf file](#sample-list)
- [How to extract subset of samples from multigenome vcf file](#Hsample-from-vcf)

<!-- /TOC -->

***

<a name="samples-list"></a>
## How to quickly extract list of samples from a vcf file ?

one line with all samples 

```ruby
grep "#CHROM" output | cut -f 10- 
```

one line by sample

```ruby
grep "#CHROM" output | cut -f 10- | xargs -n 1
```

### How to extract subset of samples from a vcf file with many samples ?

### Select two samples out of a vcf with many samples

`     java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -T SelectVariants -R reference.fa -V inputFileName.vcf -o outputFilename.vcf -sn sample1 -sn sample2
`

###### Rk1 : if you get the following error message "_Fasta dict file ... for reference ... does not exist_", please see https://www.broadinstitute.org/gatk/guide/article?id=1601 for help creating in.

###### Rk2 : more informations about GATK SelectVariants https://software.broadinstitute.org/gatk/documentation/tooldocs/current/org_broadinstitute_gatk_tools_walkers_variantutils_SelectVariants.php

### Select genotypes from a file containing a list of samples to include

`
java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -T SelectVariants -R reference.fa -V inputFileName.vcf -o outputFileName.vcf --sample_file barthii.only.RG.list  --ALLOW_NONOVERLAPPING_COMMAND_LINE_SAMPLES
`

###### Rk : if you get the following error message : "_Bad input: Samples entered on command line (through -sf or -sn)) that are not present in the VCF_", run with --ALLOW_NONOVERLAPPING_COMMAND_LINE_SAMPLES

` bcftools view -S barthii.only.RG.list inputFileName.vcf --force-samples -o outputFilename.vcf`

### Select genotypes from a file containing a list of samples to exclude

`
java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -T SelectVariants -R reference.fa -V inputFileName.vcf -o outputFileName.vcf --exclude_sample_file barthii.only.RG.list  --ALLOW_NONOVERLAPPING_COMMAND_LINE_SAMPLES
`

###### Rk : if you get the following error message : "_Bad input: Samples entered on command line (through -sf or -sn)) that are not present in the VCF_", run with --ALLOW_NONOVERLAPPING_COMMAND_LINE_SAMPLES



## How to calculate nucleotide diversity from a vcf file ?

`     vcftools --vcf inputFilename.vcf  --out outputFilename.PI  --window-pi 100000 --remove-filtered-all
`

`
grep "PI" OgOb-all-MSU7-CHR2.GATKSV.VCFTOOLS.stats-100000.windowed.pi -v | awk '{ sum+=$5; print $5,"; ",sum , "* ", NR ; } END { print "PI average :", sum / NR; }'
`