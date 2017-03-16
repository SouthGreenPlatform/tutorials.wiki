![](http://www.southgreen.fr/sites/southgreen.fr/themes/southgreen/logo.png)

***

### Description 

This page describes a serie of tools and linux commands used to manipulate raw data (fastq file) for differential expression.  

We need, in this tutorial:
* A directory with fastq files
* a reference file used for the mapping step.

### Author(s)

| Authors  | Gaetan Droc  | 
| :------------- | :------------- |
| Research Unit | UMR AGAP   |  
| Institut | <img src="http://s3f-haiti.cirad.fr/var/projets/storage/images/media/media_s3f_haiti/logo_agap/54594-1-fre-FR/logo_agap_medium.jpg" width=20%>  |

### Keywords 
fastqc, cutadapt, hitsat2, stringtie, ballgown, bedtools

### Files format
fastq, sam, bam, bed

### Date 
16/03/2017

***

## Summary

<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Getting various statistics about _fastq_ and performing a quality control check with `fastqc`](#fastqc)
- [Using `cutadapt` to remove adapters and to trim reads based on quality](#cutadapt)
- [Mapping reads with `bwa`](#bwa)
- [Processing _sam_ file with `picardtools` and `samtools`](#picardtools-samtools)
- [Local realignment around INDELS using `GATK`](#gatk-indelrealigner)
- [Variant calling using `GATK unifiedGenotyper` or `GATK haplotypeCaller` ](#gatk-ug-hc)
- [Basic Filters vcf files using `GATK` ](#gatk-filters) 


<!-- /TOC -->

***
<a name="fastqc"></a>
## Getting various statistics about _fastq_ and performing a quality control check with `fastqc`

`FastQC` perform some simple quality control checks to ensure that the raw data looks good and there are no problems or biases in data which may affect how user can usefully use it.

http://www.bioinformatics.babraham.ac.uk/projects/fastqc/

### `fastqc` command


For one file
```ruby
mkdir FastQC
qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir FastQC Leaf_CGATGT_L006_R2_017.fastq
```

Loop on every file for a directory and print command on terminal
```ruby
[droc@cc2-login RNASeq_fastq_MGX]$ for i in *fastq; do echo qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir ~/work/FastQC $i;done
qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir /homedir/droc/work/FastQC Leaf_CGATGT_L006_R1_001.fastq
qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir /homedir/droc/work/FastQC Leaf_CGATGT_L006_R1_002.fastq
qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir /homedir/droc/work/FastQC Leaf_CGATGT_L006_R1_003.fastq
qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir /homedir/droc/work/FastQC Leaf_CGATGT_L006_R1_004.fastq
qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir /homedir/droc/work/FastQC Leaf_CGATGT_L006_R1_005.fastq
qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir /homedir/droc/work/FastQC Leaf_CGATGT_L006_R1_006.fastq
qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir /homedir/droc/work/FastQC Leaf_CGATGT_L006_R1_007.fastq
qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir /homedir/droc/work/FastQC Leaf_CGATGT_L006_R1_008.fastq
qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir /homedir/droc/work/FastQC Leaf_CGATGT_L006_R1_009.fastq
```
Loop on every file for a directory and write command on a file (cmd_fastqc.sh)

`[droc@cc2-login RNASeq_fastq_MGX]$ for i in *fastq; do echo qsub -b y -q normal.q -N fastqc -V fastqc --format fastq --outdir ~/work/FastQC $i >> cmd_fastqc.sh;done`

`[droc@cc2-login RNASeq_fastq_MGX]$ ./cmd_fastqc.sh `


[droc@cc2-login FastQC]$ ls
Leaf_CGATGT_L006_R2_017_fastqc.html  Leaf_CGATGT_L006_R2_017_fastqc.zip

<a name="cutadapt"></a>
## Using `cutadapt` to remove adapters and to trim reads based on quality 

`Cutadapt` is a tool specifically designed to remove adapters from NGS data. 
https://code.google.com/p/cutadapt/

### `cutadadapt` command

```ruby
module load bioinfo/cutadapt/1.8.1

for i in *fastq; do echo qsub -q normal.q -b yes -V -N CUTADAPT cutadapt -a AGATCGGAAGAGCG -O 10 -q 20,20 -f fastq -m 30 -o /work/droc/sugarcane/cutadapt/$i.cutadapt.fastq /work/NGSwaiting4newNAS/sugarcane/BackupCarine/RNASeq/RNASeq_fastq_MGX/$i >> cmd_cutadapt.sh ;done
./cmd_cutadapt.sh
```

`Cutadapt` supports trimming of multiple types of adapters:

| Adapter type  | Command-line option | 
| :------------- | :------------- |
| 3’ adapter | -a ADAPTER |
| 5’ adapter |	-g ADAPTER|
| 5’ or 3’ (both possible) |	-b ADAPTER |

-q 30, 30 : by default, only the 3’ end of each read is quality-trimmed. If you want to trim the 5’ end as well, use the -q option with two comma-separated cutoffs

-p is the short form of --paired-output. The option -B is used here to specify an adapter sequence that cutadapt should remove from the second read in each pair.



<a name="bwa"></a>
## Mapping reads with `bwa`

http://bio-bwa.sourceforge.net/

There are several steps involved in mapping sequence reads.

### Creating an index of the reference genome with `bwa index`

```ruby
bwa index -a is
```

```is``` for short genome and ```bwtsw``` for genome >2Gb

### Performing mapping with `bwa aln` and `bwa sampe/samse`

Getting _sai_ files with `bwa aln`

```ruby
bwa aln reference file_forward.fastq > file_forward.sai
bwa aln reference file_reverse.fastq > file_reverse.sai
```

Getting _sam_ file with `bwa sampe` (paired)

Here is a description for the contents of the SAM file: https://samtools.github.io/hts-specs/SAMv1.pdf

```ruby
bwa sampe reference file_forward.sai file_reverse.sai  file_forward.fastq file_reverse.fastq -f file.sam  -r '@RG        ID:RG  SM:RG  PL:Illumina'
```

Getting _sam_ file with `bwa samse` (single)

```ruby
bwa samse reference file.sai file.fastq file_reverse.fastq -f file.sam  -r '@RG        ID:RG  SM:RG  PL:Illumina'
```

### Performing mapping with `bwa mem`

```ruby
bwa mem  reference file.fastq  file_reverse.fastq  -R '@RG\tID:RC3\tSM:RC3\tPL:Illumina' > file.sam 
```

<a name="picardtools-samtools"></a>
## Processing sam file with `picardtools` and `samtools`
https://broadinstitute.github.io/picard/
http://samtools.sourceforge.net/

### Creating Reference dictionary and indexes

with `picardtools CreateSequenceDictionary`

```ruby
/usr/bin/java -Xmx8g  -jar /us/local/picard-tools-2.5.0/picard.jar CreateSequenceDictionary REFERENCE=Reference.fasta OUTPUT=Reference.dict
```

with `samtools faidx` 

```ruby
samtools faidx Rreference.fasta
```

### Converting the _sam_ file into a _bam_ file and sorting the _bam_ file 

```ruby
/usr/bin/java -Xmx12g -jar /usr/local/picard-tools-2.5.0/picard.jar SortSam  CREATE_INDEX=TRUE VALIDATION_STRINGENCY=SILENT SORT_ORDER=coordinate  INPUT=file.BWASAMPE.sam OUTPUT=file.PICARDTOOLSSORT.bam
```
The _bam_ index (_.bai_) is created auomtically by `picardtools` (`samtools index` command unnecessary)

### Getting some stats from _bam_ file

```ruby
samtools flagstat file.PICARDTOOLSSORT.bam
```

```smaltalk
14524094 + 0 in total (QC-passed reads + QC-failed reads)
0 + 0 secondary
0 + 0 supplimentary
0 + 0 duplicates
11219302 + 0 mapped (77.25%:-nan%)
0 + 0 paired in sequencing
0 + 0 read1
0 + 0 read2
0 + 0 properly paired (-nan%:-nan%)
0 + 0 with itself and mate mapped
0 + 0 singletons (-nan%:-nan%)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```

```ruby
samtools idxstats file.PICARDTOOLSSORT.bam
```

The output is TAB-delimited with each line consisting of reference sequence name, sequence length, # mapped reads and # unmapped reads. It is written to stdout.

```smalltalk
Chromosome_8.1	7978604	2274010	0
Chromosome_8.2	8319966	2274086	0
Chromosome_8.3	6606598	1774006	0
Chromosome_8.4	5546968	1483879	0
Chromosome_8.5	4490059	1217779	0
Chromosome_8.6	4133993	1132535	0
Chromosome_8.7	3415785	945505	0
Chromosome_8.8	535760	117502	0
*	0	0	3304792
```

### Remove multimapping and improperly paired reads with `samtools view`

https://broadinstitute.github.io/picard/explain-flags.html
https://ppotato.wordpress.com/2010/08/25/samtool-bitwise-flag-paired-reads/

```ruby
# Reads correctly mapped extracted
samtools view -h -b -f=0*02 -o file.SAMTOOLSVIEW-MAPPED.bam file.PICARDTOOLSSORT.bam

# Unmapped reads extracted
samtools view -h -b -F=0*02 -o file.SAMTOOLSVIEW-UNMAPPED.bam file.PICARDTOOLSSORT.bam
```

### Creating index of the last bam generated with `samtools index`

```ruby
samtools index file.SAMTOOLSVIEW-MAPPED.bam
```

### Adding read group with `picardtools AddOrReplaceReadGroups`

... if they haven't been added precedently

```ruby
/usr/bin/java -Xmx12g -jar /usr/local/picard-tools-2.5.0/picard.jar AddOrReplaceReadGroups INPUT=20135.SAMTOOLSVIEW-MAPPED.bam OUTPUT=20135.PICARDTOOLSADDORREPLACEREADGROUPS.bam RGPL=Illumina RGLB=20135 RGPU=20135 RGSM=20135 CREATE_INDEX=True VALIDATION_STRINGENCY=LENIENT > 20135.PICARDTOOLSADDORREPLACEREADGROUPS.log
```

- RGPL= Read Group Platform (i.e. Illumina)
- RGLB= Read Group Library (i.e. DNA preparation library identity i.e "HG19")
- RGPU= Read Group Platform Unit (i.e Barcode)
- RGSM= Read Group Sample Name (i.e. Sample Name)
 
### Marking duplicates with `picardtools AddOrReplaceReadGroups`

... if it is necessary

```ruby
/usr/bin/java -Xmx12g -jar /usr/local/picard-tools-2.5.0/picard.jar MarkDuplicates INPUT=20135.SAMTOOLSVIEW-MAPPED.bam OUTPUT=20135.PICARDTOOLSMARKDUPLICATES.bam METRICS_FIL=metrics.txt CREATE_INDEX=True VALIDATION_STRINGENCY=LENIENT > 20135.PICARDTOOLSADDORREPLACEREADGROUPS.log
```

<a name="gatk-indelrealigner"></a>
## Local realignment around INDELS using `GATK` 
 
https://www.broadinstitute.org/gatk/

### Firstly, creating a target list of intervals which need to be realigned with `gatk realignerTargetCreator`

```ruby
/usr/bin/java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -T RealignerTargetCreator  -R reference -I file.bam -o file.GATKREALIGNERTARGETCREATOR.intervals 
```

### Then, perform realignment of the target intervals with `gatk indelRealigner`

```ruby
/usr/bin/java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -T IndelRealigner  -R reference -I file.bam -targetIntervals file.GATKREALIGNERTARGETCREATOR.intervals -o file.GATKINDELREALIGNER.bam
```

<a name="gatk-ug-hc"></a>
## Variant calling using `GATK unifiedGenotyper` or `GATK haplotypeCaller` 
 

### `GATK haplotypeCaller` 

```ruby
/usr/bin/java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -rf BadCigar  -T HaplotypeCaller  -R reference -I file-ind1.PICARDTOOLSMARKDUPLICATES.bam -I  file-ind2.PICARDTOOLSMARKDUPLICATES.bam  -o file.GATKHAPLOTYPECALLER.vcf
```

### `GATK unifiedGenotyper` 

```ruby
/usr/bin/java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -rf BadCigar   -T UnifiedGenotyper -R reference -I file.bam  -o file.GATKUNIFIEDGENOTYPER.vcf
````

<a name="gatk-filters"></a>
## Basic Filters vcf files using `GATK`
 
### gatk variantFiltration 

```ruby
/usr/bin/java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -T VariantFiltration --filterName 'FILTER-DP' --filterExpression 'DP<10 || DP>600' --filterName 'LowQual' --filterExpression 'QUAL<30'   -R /reference -o file.GATKVARIANTFILTRATION.vcf --variant file.GATKHAPLOTYPECALLER.vcf
```

### gatk selectVariants

```ruby
/usr/bin/java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -selectType SNP -T SelectVariants  -R reference --variant file.GATKVARIANTFILTRATION.vcf -o file.GATKSELECTVARIANT.vcf
````

*** 
## More informations
cf. NGS trainings and linux trainings