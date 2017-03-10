***

### Description 

This page describe a serie of linux commands to detect polymorphism from raw data (fastq files) to polymorphism file (vcf).  
We used in this tutorial 2 fastq files paired, reference file used for the mapping step.

### Author(s)

| Authors  | Christine Tranchant-Dubreuil  | 
| :------------- | :------------- |
| Research Unit | UMR DIADE   |  
| Institut | <img src="https://www.ird.fr/extension/ird/design/ird/images/picto/logo_ird.png" width=20%>  |

### Keywords 
fastq-stats, fastqc, cutadapt, bwa, samtools, gatk, picardtools

### Date 
07/03/2017

***

## Summary

<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Getting basic informations about fastq files](#Getting-basic-informations-about-fastq-files)
- [Getting basic informations about sequences (number, length etc.) with ea-utils](#ea-utils)
- [Getting basic informations about sequences and performing a quality control check with fastqc](#fastqc)
- [Using cutadapt to remove adapters and to trim reads based on quality ](#cutadapt)
- [Mapping reads with bwa](#bwa)
- [Processing sam file with picardtools and samtools](#picardtools-samtools)

<!-- /TOC -->

***

<a name="Getting-basic-informations-about-fastq-files"></a>
## Getting basic informations about fastq files (file size, sequences number)

### How to get fastq file size 

```ruby
[tranchant@master0 ~]$ du -sh *fastq 
311M    C3KB2ACXX_5_12_11_debar.fastq
525M    C3KB2ACXX_5_12_12_debar.fastq
```

### How to get sequences number by fastq files  (uncompressed files only)

```ruby
[tranchant@master0 ~]$ wc -l *.fastq | awk '{ print $2" \t "$1/4}'
C3KB2ACXX_5_12_11_debar.fastq 	 1354891
C3KB2ACXX_5_12_12_debar.fastq 	 2249353
C3KB2ACXX_5_12_1_debar.fastq 	 1231436
C3KB2ACXX_5_12_3_debar.fastq 	 953312
C3KB2ACXX_5_12_7_debar.fastq 	 3144855
C3KB2ACXX_5_13_2_debar.fastq 	 0
```

<a name="ea-utils"></a>
##  Getting basic informations about sequences (number, length etc.) with ea-utils 

### Why to use ea-utils

This software runs quickly, more rapid than fastqc and we can quickly parse the output with some basics linux command
https://code.google.com/p/ea-utils/

### How to display help manual

```smalltalk
[tranchant@master0 ~]$ fastq-stats -help

Usage: fastq-stats [options] <fastq-file>
...

```

### How to use fastq-stats with one fastq file

```ruby
[tranchant@node11 FASTQ]$ fastq-stats -D PdFIE94_R1.fq.gz 
reads	15034838
len	144
len mean	144.0000
len stdev	0.0000
len min	144
phred	33
window-size	2000000
cycle-max	35
qual min	2
qual max	42
qual mean	40.2191
qual stdev	4.8129
%A	25.5314
%C	26.3730
%G	22.4570
%T	25.6209
%N	0.0178
total bases	2165016672
```

### How to use fastq-stats with one fastq file and to save results into one file 

```ruby
[tranchant@node11 FASTQ]$ fastq-stats -D PdFIE94_R1.fq.gz > PdFIE94_R1.fq.gz.fastq-stats 

[tranchant@node11 FASTQ]$ cat PdFIE94_R1.fq.gz.fastq-stats 
reads	15034838
len	144
len mean	144.0000
len stdev	0.0000
len min	144
phred	33
window-size	2000000
cycle-max	35
qual min	2
qual max	42
qual mean	40.2191
qual stdev	4.8129
%A	25.5314
%C	26.3730
%G	22.4570
%T	25.6209
%N	0.0178
total bases	2165016672

```


### How to use fastq-stats on several fq files

```ruby
[tranchant@node11 FASTQ]$ ls *fq.gz  | cut -f1 | sed 's/^\(.*\)$/fastq-stats -D \1 > \1.fastq-stats/'  
fastq-stats PdFIE94_R1.fq.gz
fastq-stats PdFIE94_R2.fq.gz
fastq-stats PdFIE95_R1.fq.gz
fastq-stats PdFIE95_R2.fq.gz
fastq-stats PdFIE96_R1.fq.gz
fastq-stats PdFIE96_R2.fq.gz
fastq-stats PdFIE98_R1.fq.gz
fastq-stats PdFIE98_R2.fq.gz
fastq-stats PdFIE99b_R1.fq.gz
fastq-stats PdFIE99b_R2.fq.gz
fastq-stats PdFIE99_R1.fq.gz
fastq-stats PdFIE99_R2.fq.gz

# If you have the same print on your terminal, you can execute every fastq-stats command by adding _| sh_
[tranchant@node11 FASTQ]$ ls *fq.gz  | cut -f1 | sed 's/^\(.*\)$/fastq-stats -D \1 > \1.fastq-stats/'  | sh

#Check that the files have been created
[tranchant@node11 FASTQ]$ ls *fastq-stats -al
-rw-r--r-- 1 tranchant ggr 883  9 mars  21:40 PdFIE94_R1.fq.gz.fastq-stats
-rw-r--r-- 1 tranchant ggr 881  9 mars  21:40 PdFIE94_R2.fq.gz.fastq-stats
-rw-r--r-- 1 tranchant ggr 883  9 mars  21:41 PdFIE95_R1.fq.gz.fastq-stats
-rw-r--r-- 1 tranchant ggr 881  9 mars  21:42 PdFIE95_R2.fq.gz.fastq-stats
-rw-r--r-- 1 tranchant ggr 881  9 mars  21:43 PdFIE96_R1.fq.gz.fastq-stats
-rw-r--r-- 1 tranchant ggr 881  9 mars  21:43 PdFIE96_R2.fq.gz.fastq-stats
-rw-r--r-- 1 tranchant ggr 883  9 mars  21:44 PdFIE98_R1.fq.gz.fastq-stats
-rw-r--r-- 1 tranchant ggr 881  9 mars  21:45 PdFIE98_R2.fq.gz.fastq-stats
-rw-r--r-- 1 tranchant ggr   0  9 mars  21:45 PdFIE99b_R1.fq.gz.fastq-stats

#check one file
[tranchant@node11 FASTQ]$ cat PdFIE94_R1.fq.gz.fastq-stats
reads	15034838
len	144
len mean	144.0000
len stdev	0.0000
len min	144
phred	33
window-size	2000000
cycle-max	35
qual min	2
qual max	42
qual mean	40.2191
qual stdev	4.8129
%A	25.5314
%C	26.3730
%G	22.4570
%T	25.6209
%N	0.0178
total bases	2165016672
[tranchant@node11 FASTQ]$ 
```

How to get a tab file from all files generated by the command ```ls | cut | sed | sh````

```ruby
# To generate a header
[tranchant@node11 FASTQ]$ cut -f1 PdFIE94_R1.fq.gz.fastq-stats | paste -s - - > all.stats

# To display header file
[tranchant@node11 FASTQ]$ head all.stats 
reads	len	len mean	len stdev	len min	phred	window-size	cycle-max	qual min	qual max	qual mean	qual stdev	%A	%C	%G	%T	%N	total bases

# To parse every file and to create a tab-delimited file
[tranchant@node11 FASTQ]$ awk 'BEGIN { num=0;  }  { num++; if (num == 1) { print FILENAME }  print $NF; if (num == 18) {print "\n"; num=0; } } END {  } ' *fastq-stats   |   awk ' BEGIN { RS="\n\n"; ;} { print $1,$3,$4,$5,$6,$7,$8,$9,$10,$11,$12,$13,$14,$15,$16,$17,$18,$19;}' >> all.stats

# Display 10 first lines of the file all.stats
[tranchant@node11 FASTQ]$ head all.stats 
reads	len	len mean	len stdev	len min	phred	window-size	cycle-max	qual min	qual max	qual mean	qual stdev	%A	%C	%G	%T	%N	total bases
PdFIE94_R1.fq.gz.fastq-stats 144 144.0000 0.0000 144 33 2000000 35 2 42 40.2191 4.8129 25.5314 26.3730 22.4570 25.6209 0.0178 2165016672
PdFIE94_R2.fq.gz.fastq-stats 151 151.0000 0.0000 151 33 2000000 35 2 42 34.8602 10.4600 26.6998 23.6108 22.8715 26.4631 0.3548 2270260538
PdFIE95_R1.fq.gz.fastq-stats 143 143.0000 0.0000 143 33 2000000 35 2 42 40.1422 4.9354 25.2075 26.6116 22.5737 25.5869 0.0202 1873211197
PdFIE95_R2.fq.gz.fastq-stats 151 151.0000 0.0000 151 33 2000000 35 2 42 35.0387 10.3787 26.5003 24.0084 23.0377 26.0990 0.3546 1978006229
PdFIE96_R1.fq.gz.fastq-stats 143 143.0000 0.0000 143 33 2000000 35 2 42 40.1133 4.9931 25.0246 26.6680 22.6115 25.6756 0.0204 1488540911
PdFIE96_R2.fq.gz.fastq-stats 151 151.0000 0.0000 151 33 2000000 35 2 42 34.9494 10.4096 26.5905 24.0838 23.1924 25.7780 0.3554 1571815927
PdFIE98_R1.fq.gz.fastq-stats 143 143.0000 0.0000 143 33 2000000 35 2 42 40.2191 4.8173 25.3874 26.4649 22.4244 25.7031 0.0201 1443785200
PdFIE98_R2.fq.gz.fastq-stats 151 151.0000 0.0000 151 33 2000000 35 2 42 35.0267 10.3824 26.6316 23.8662 22.8668 26.2791 0.3564 1524556400
```

<a name="fastqc"></a>
## Getting basic informations about sequences and performing a quality control check with fastqc

### Why to use fastqc

FastQC perform some simple quality control checks to ensure that the raw data looks good and there are no problems or biases in data which may affect how user can usefully use it.

http://www.bioinformatics.babraham.ac.uk/projects/fastqc/

### fastqc command

```ruby
[tranchant@master0 ~]$ fastqc *.fastq -o .
[tranchant@master0 ~]$ ls 
total 543577236
drwxr-xr-x 4 tranchant ggr                4096  9 mars  22:11 PdFIE94_R1.fq_fastqc
-rw-r--r-- 1 tranchant ggr              225516  9 mars  22:11 PdFIE94_R1.fq_fastqc.zip
```

<a name="cutadapt"></a>
## Using cutadapt to remove adapters and to trim reads based on quality 

### Why to use cutadapt
Cutadapt is tool specifically designed to remove adapters from NGS data. To see the full list of help and options, type:

```smalltalk
cutadapt -h
````
https://code.google.com/p/cutadapt/

### cutadadapt command


```ruby
cutadapt  -q 30,30 -m 35  -B GATCGGAAGAGCACACGTCTGAACTCCAGTCACATCACGATCTCGTATGCCGTCTTCTGCTTG -B GTTCGTCTTCTGCCGTATGCTCTAGCACTACACTGACCTCAAGTCTGCACACGAGAAGGCTAG -b GATCGGAAGAGCACACGTCTGAACTCCAGTCACATCACGATCTCGTATGCCGTCTTCTGCTTG -b GTTCGTCTTCTGCCGTATGCTCTAGCACTACACTGACCTCAAGTCTGCACACGAGAAGGCTAG-o P1_R1.CUTADAPT.fastq.gz -p P1_R2.CUTADAPT.fastq.gz P1_R1.fq.gz P1_R2.fq.gz
```

Cutadapt supports trimming of multiple types of adapters:

| Adapter type  | Command-line option | 
| :------------- | :------------- |
| 3’ adapter | -a ADAPTER |
| 5’ adapter |	-g ADAPTER|
| 5’ or 3’ (both possible) |	-b ADAPTER |

-q 30, 30 : by default, only the 3’ end of each read is quality-trimmed. If you want to trim the 5’ end as well, use the -q option with two comma-separated cutoffs

-p is the short form of --paired-output. The option -B is used here to specify an adapter sequence that cutadapt should remove from the second read in each pair.



<a name="bwa"></a>
## Mapping reads with bwa

http://bio-bwa.sourceforge.net/

There are several steps involved in mapping sequence reads/

### To make an index of the reference genome with bwa index

```ruby
bwa index -a is
```

```is``` for short genome and ```bwtsw``` for genome >2Gb

### Performing mapping with bwa aln and bwa sampe/samse

Getting sai files with bwa aln

```ruby
bwa aln reference file_forward.fastq > file_forward.sai
bwa aln reference file_reverse.fastq > file_reverse.sai
```

Getting sam file with bwa sampe (paired)
Here is a description for the contents of the SAM file: https://samtools.github.io/hts-specs/SAMv1.pdf

```ruby
bwa sampe reference file_forward.sai file_reverse.sai  file_forward.fastq file_reverse.fastq -f file.sam  -r '@RG        ID:RG  SM:RG  PL:Illumina'
```

Getting sam file with bwa samse (single)

```ruby
bwa samse reference file.sai file.fastq file_reverse.fastq -f file.sam  -r '@RG        ID:RG  SM:RG  PL:Illumina'
```

### Performing mapping with bwa mem

```ruby
/bwa mem  reference file.fastq  file_reverse.fastq  -R '@RG\tID:RC3\tSM:RC3\tPL:Illumina' > file.sam 
```

<a name="picardtools-samtools"></a>
## Processing sam file with picardtools and samtools
https://broadinstitute.github.io/picard/
http://samtools.sourceforge.net/

### Create indexes with picardtools CreateSequenceDictionary

```ruby
/usr/local/java/latest/bin/java -Xmx8g  -jar /us/local/picard-tools-2.5.0/picard.jar CreateSequenceDictionary REFERENCE=../Reference.fasta OUTPUT=../Reference.dict
```


### Convert the sam file to a bam file and sort the bam file 

```ruby
/usr/bin/java -Xmx12g -jar /usr/local/picard-tools-2.5.0/picard.jar SortSam  CREATE_INDEX=TRUE VALIDATION_STRINGENCY=SILENT SORT_ORDER=coordinate  INPUT=file.BWASAMPE.sam OUTPUT=file.PICARDTOOLSSORT.bam
```
Le fichier bam est indexé automatiquement

### Getting some stats
samtools flagstat
samtools idxstats

### Remove multimapping and improperly paired reads with samtools view

```ruby
# Reads correctly mapped extracted
samtools view -h -b -f=0*02 -o file.SAMTOOLSVIEW-MAPPED.bam file.PICARDTOOLSSORT.bam
samtools view -h -b -F=4 -o file.SAMTOOLSVIEW-MAPPED.bam file.PICARDTOOLSSORT.bam</pre>

# Unmapped reads extracted
samtools view -h -b -F=0*02 -o file.SAMTOOLSVIEW-UNMAPPED.bam file.PICARDTOOLSSORT.bam
```

samtools index

samtools faidx

samtools faidx reference.fasta



## picardtools AddOrReplaceReadGroups

```ruby
/usr/local/java/latest/bin/java -Xmx12g -jar /home/sabotf/sources/picard-tools/AddOrReplaceReadGroups.jar INPUT=20135.SAMTOOLSVIEW-MAPPED.bam OUTPUT=20135.PICARDTOOLSADDORREPLACEREADGROUPS.bam RGPL=Illumina RGLB=20135 RGPU=20135 RGSM=20135 CREATE_INDEX=True VALIDATION_STRINGENCY=LENIENT > 20135.PICARDTOOLSADDORREPLACEREADGROUPS.log
</pre>

>RGPL= Read Group Platform (i.e. Illumina)
>RGLB= Read Group Library (i.e. DNA preparation library identity i.e "HG19")
>RGPU= Read Group Platform Unit (i.e Barcode)
>RGSM= Read Group Sample Name (i.e. Sample Name)
````
Rk: ?? picard error: Exception in thread "main" net.sf.samtools.SAMFormatException: SAM validation error: ERROR: Read name CIGAR M operator maps off end of reference ??
http://seqanswers.com/forums/archive/index.php/t-16905.html
Use option => VALIDATION_STRINGENCY=LENIENT

Rk: ??indispensable for running gatk realignerTargetCreator??

 
## samtools index

## gatk
 
https://www.broadinstitute.org/gatk/

#### gatk realignerTargetCreator

* <pre>/usr/local/java/latest/bin/java -Xmx12g -jar /home/sabotf/sources/GenomeAnalysisTK/GenomeAnalysisTK.jar -T RealignerTargetCreator --fix_misencoded_quality_scores -fixMisencodedQuals -R ../Reference.fasta -I ../RC3.SAMTOOLSVIEW.bam -o ../RC3.GATKREALIGNERTARGETCREATOR.intervals

/usr/java/jre1.7.0_51/bin/java -Xmx12g -jar /usr/local/GenomeAnalysisTK-3.3/GenomeAnalysisTK.jar -T RealignerTargetCreator -nt 4  -R ../Reference.fasta -I ../RC3.SAMTOOLSVIEW.bam -o ../RC3.GATKREALIGNERTARGETCREATOR.intervals
</pre>

#### gatk indelRealigner

* <pre>/usr/local/java/latest/bin/java -Xmx12g -jar /home/sabotf/sources/GenomeAnalysisTK/GenomeAnalysisTK.jar -T IndelRealigner --fix_misencoded_quality_scores -fixMisencodedQuals -R ../Reference.fasta -I ../RC3.SAMTOOLSVIEW.bam -targetIntervals ../RC3.GATKREALIGNERTARGETCREATOR.intervals -o ../RC3.GATKINDELREALIGNER.bam

/usr/java/jre1.7.0_51/bin/java -Xmx12g -jar /usr/local/GenomeAnalysisTK-3.3/GenomeAnalysisTK.jar -T IndelRealigner -R ../Reference.fasta -I ../RC3.SAMTOOLSVIEW.bam -targetIntervals ../RC3.GATKREALIGNERTARGETCREATOR.intervals -o ../RC3.GATKINDELREALIGNER.bam 
</pre>

??Rk : Change --fix_misencoded_quality_scores -fixMisencodedQuals  for  --read_filter NotPrimaryAlignment => error :1.	Error caching SAM record, ..., which is usually caused by malformed SAM/BAMfiles in which multiple identical copies of a read are present.??

## samtools index

## picardtools markDuplicates

* <pre>usr/local/java/latest/bin/java -Xmx12g  -jar /home/sabotf/sources/picard-tools/MarkDuplicates.jar INPUT=../RC3.GATKINDELREALIGNER.bam OUTPUT=../RC3.PICARDTOOLSMARKDUPLICATES.bam METRICS_FILE=../RC3.PICARDTOOLSMARKDUPLICATES.bamDuplicates VALIDATION_STRINGENCY=SILENT</pre>

## samtools index%_  


## GATK

####  haplotypeCaller

<pre>/usr/local/java/latest/bin/java -Xmx12g -jar /home/sabotf/sources/GenomeAnalysisTK/GenomeAnalysisTK.jar -T HaplotypeCaller -R ../Reference.fasta -I ../RC3.PICARDTOOLSMARKDUPLICATES.bam -I ../RC3Single.PICARDTOOLSMARKDUPLICATES.bam -o ../GATKHAPLOTYPECALLER.vcf --filter_mismatching_base_and_quals

/usr/java/jre1.7.0_51/bin/java -Xmx12g -jar /usr/local/GenomeAnalysisTK-3.3/GenomeAnalysisTK.jar -T HaplotypeCaller -R ../Reference.fasta -I ../RC3.PICARDTOOLSMARKDUPLICATES.bam -I ../RC3Single.PICARDTOOLSMARKDUPLICATES.bam -o ../GATKHAPLOTYPECALLERbis.vcf

</pre>

??Rk:  --filter_mismatching_base_and_quals => error= is malformed: BAM file has a read with mismatching number of bases and base qualities.
http://gatkforums.broadinstitute.org/discussion/1429/error-bam-file-has-a-read-with-mismatching-number-of-bases-and-base-qualities

#### gatk variantFiltration 
<pre>/usr/local/java/latest/bin/java -Xmx12g -jar /home/sabotf/sources/GenomeAnalysisTK/GenomeAnalysisTK.jar -T VariantFiltration -R ../Reference.fasta --variant ../GATKHAPLOTYPECALLER.vcf -o ../GATKVARIANTFILTRATION.vcf

/usr/java/jre1.7.0_51/bin/java -Xmx12g -jar /usr/local/GenomeAnalysisTK-3.3/GenomeAnalysisTK.jar -T VariantFiltration -R ../Reference.fasta --variant ../GATKHAPLOTYPECALLER.vcf -o ../GATKVARIANTFILTRATION.vcf

</pre>

#### gatk selectVariants
<pre>/usr/local/java/latest/bin/java -Xmx12g -jar /home/sabotf/sources/GenomeAnalysisTK/GenomeAnalysisTK.jar -T SelectVariants -R ../Reference.fasta --variant ../GATKVARIANTFILTRATION.vcf -o ../GATKSELECTVARIANTS.vcf

/usr/java/jre1.7.0_51/bin/java -Xmx12g -jar /usr/local/GenomeAnalysisTK-3.3/GenomeAnalysisTK.jar -T SelectVariants -R ../Reference.fasta --variant ../GATKVARIANTFILTRATION.vcf -o ../GATKSELECTVARIANTS.vcf

</pre>

***

LICENSE: This documentation and all textual/graphic site content is licensed under the Creative Commons blabaa