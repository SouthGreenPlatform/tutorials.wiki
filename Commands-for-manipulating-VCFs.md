![](http://www.southgreen.fr/sites/southgreen.fr/themes/southgreen/logo.png)

***

### Description 

This page describes some tools to manipulate and to extract easily informations from _vcf_ file.  

We need, in this tutorial:
* a vcf file
* a reference file used for the mapping step.

### Author(s)

| Authors  | Christine Tranchant-Dubreuil  | 
| :------------- | :------------- |
| Research Unit | UMR DIADE   |  
| Institut | <img src="https://www.ird.fr/extension/ird/design/ird/images/picto/logo_ird.png" width=20%>  |

### Keywords 
 `gatk`, `bcftools`, `vcftools`

### Files format
vcf

### Date 
07/03/2017

***

## Summary

<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Extracting list of samples from a vcf file with `grep`and `cut`commands](#sample-list)
- [Extracting a subset of samples from a multigenome vcf file with `GATK selectVariants`](#sample-from-vcf-gatk)
- [Extracting a subset of samples from a multigenome vcf file with `bcftools`](#sample-from-vcf-bcftools)
- [Calculating the nucleotide diversity from a vcf file with `vcftools`](#calculating-pi)

<!-- /TOC -->

***

<a name="sample-list"></a>
## Extracting list of samples from a vcf file with `grep`and `cut`commands

one line with all samples 

```ruby
grep "#CHROM" output | cut -f 10- 
```

one line by sample

```ruby
grep "#CHROM" output | cut -f 10- | xargs -n 1
```

<a name="sample-from-vcf-gatk"></a>
## Extracting a subset of samples from a multigenome vcf file with `GATK selectVariants`

#### Select two samples out of a vcf with many samples 

```ruby
java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -T SelectVariants -R reference.fa -V inputFileName.vcf -o outputFilename.vcf -sn sample1 -sn sample2
```

###### Rk : if you get the following error message "_Fasta dict file ... for reference ... does not exist_", please see https://www.broadinstitute.org/gatk/guide/article?id=1601 for help creating in.


#### Select genotypes from a file containing a list of samples to include 

```ruby
java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -T SelectVariants -R reference.fa -V inputFileName.vcf -o outputFileName.vcf --sample_file barthii.only.RG.list  --ALLOW_NONOVERLAPPING_COMMAND_LINE_SAMPLES
```

#### Select genotypes from a file containing a list of samples to exclude

```ruby
java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -T SelectVariants -R reference.fa -V inputFileName.vcf -o outputFileName.vcf --exclude_sample_file barthii.only.RG.list  --ALLOW_NONOVERLAPPING_COMMAND_LINE_SAMPLES
```

###### Rk : if you get the following error message : "_Bad input: Samples entered on command line (through -sf or -sn)) that are not present in the VCF_", run with --ALLOW_NONOVERLAPPING_COMMAND_LINE_SAMPLES


<a name="sample-from-vcf-bcftools"></a>
## Extracting a subset of samples from a multigenome vcf file with `bcftools`
#### Select genotypes from a file containing a list of samples to include with `bcftools`

```ruby
bcftools view -S barthii.only.RG.list inputFileName.vcf --force-samples -o outputFilename.vcf`
```


<a name="calculating-pi"></a>
## Calculating the nucleotide diversity from a vcf file with `vcftools`

```ruby
vcftools --vcf inputFilename.vcf  --out outputFilename.PI  --window-pi 100000 --remove-filtered-all
```

```ruby
grep "PI" OgOb-all-MSU7-CHR2.GATKSV.VCFTOOLS.stats-100000.windowed.pi -v | awk '{ sum+=$5; print $5,"; ",sum , "* ", NR ; } END { print "PI average :", sum / NR; }'
```