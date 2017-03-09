***

### Description 

This page describe a serie of linux commands to detect polymorphism from raw data (fastq files) to polymorphism file (vcf).  

### Author(s)

| Authors  | Christine Tranchant-Dubreuil  | 
| :------------- | :------------- |
| Research Unit | UMR DIADE   |  
| Institut | <img src="https://www.ird.fr/extension/ird/design/ird/images/picto/logo_ird.png" width=20%>  |

#### Keywords 

### Date 

07/03/2017

***

##  Getting basic informations about fastq files : fastq file size, sequences number

### how to get fastq file size 

```ruby
du -sh *fastq 
311M    C3KB2ACXX_5_12_11_debar.fastq
525M    C3KB2ACXX_5_12_12_debar.fastq
```

### How to get sequences number by fastq files  (uncompressed files only)

```ruby
wc -l *.fastq | awk '{ print $2" \t "$1/4}'
C3KB2ACXX_5_12_11_debar.fastq 	 1354891
C3KB2ACXX_5_12_12_debar.fastq 	 2249353
C3KB2ACXX_5_12_1_debar.fastq 	 1231436
C3KB2ACXX_5_12_3_debar.fastq 	 953312
C3KB2ACXX_5_12_7_debar.fastq 	 3144855
C3KB2ACXX_5_13_2_debar.fastq 	 0
```

##  Getting basic informations about sequences (uncompressed) : sequences number, length etc. -  ea-utils software --> very fast

#### url : https://code.google.com/p/ea-utils/

#### To display the manual

```smalltalk
[tranchant@master0 ~]$ fastq-stats -help

Usage: fastq-stats [options] <fastq-file>

Version: 1.01 $Id$

Produces lots of easily digested statistics for the files listed

Options

-c     cyclemax: max cycles for which following quality stats are produced [35]
-w INT window: max window size for generating duplicate read statistics [2000000]
-d     debug: prints out debug statements
-D     don't do duplicate read statistics
-s INT number of top duplicate reads to display
-x FIL output fastx statistics (requires an output filename)
-b FIL output base breakdown by per phred quality at every cycle.
       It sets cylemax to longest read length
-L FIL Output length counts 


The following data are printed to stdout:

  reads			: #reads in the fastq file
  len 	                : read length. mean and stdev are provided for variable read lengths
  phred			: phred scale used
  window-size		: Number of reads used to generate duplicate read statistics
  cycle-max		: Number of bases to assess for duplicity
  dups			: Number of reads that are duplicates
  %dup			: Pct reads that are duplcate
  unique-dup seq	: Number sequences that are duplicated
  min dup count		: Smallest duplicate tally for any duplicate sequence
  dup seq <rank> <count> <sequence> 
  			: Lists top 10 most frequent duplicate reads along with count mean and stdev
  qual			: Base Quality min, max and mean
  %A,%T,%C,%G		: base percentages
  total bases		: total number of bases

```

#### Command example

```ruby
[tranchant@node11 FASTQ]$fastq-stats -D PdFIE94_R1.fq.gz 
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


cut -f1 C3KB2ACXX_5_CCCA8_debar.fastq.fastq-stats | paste -s - - > all.stats
```


#### Command example to execute fastq-stats on several fq file

```ruby
[tranchant@node11 FASTQ]$ls *fq.gz  | cut -f1 | sed 's/^\(.*\)$/fastq-stats \1/'  

#terminal
[tranchant@node11 FASTQ]$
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

# If your output is similar, you can execute the command by adding | sh
[tranchant@node11 FASTQ]$ls *fq.gz  | cut -f1 | sed 's/^\(.*\)$/fastq-stats \1/'  

#terminal

awk 'BEGIN { num=0;  }  { num++; if (num == 1) { print FILENAME }  print $NF; if (num == 18) {print "\n"; num=0; } } END {  } ' *stats  |  awk ' BEGIN { RS="\n\n"; ;} { print $1,$3,$4,$5,$6,$7,$8,$9,$10,$11,$12,$13,$14,$15,$16,$17,$18,$19;}' >> all.stats
```

## fastqc

http://www.bioinformatics.babraham.ac.uk/projects/fastqc/
* <pre>fastqc *.fastq -o </tt>.</pre>


##  cutadapt

https://code.google.com/p/cutadapt/
[[revseq]] obligatary
* <pre>...</pre>

## bwa

http://bio-bwa.sourceforge.net/

#### bwa index

* <pre>bwa index -a is</pre>

Rk : ??is for short genome and bwtsw  is for genome >2Gb??

#### bwa aln

* <pre>
bwa aln reference file_forward.fastq > file_forward.sai

bwa aln reference file_reverse.fastq > file_reverse.sai
</pre> 

#### bwa sampe / samse

* <pre>bwa sampe reference file_forward.sai file_reverse.sai  file_forward.fastq file_reverse.fastq -f file.sam  -r '@RG        ID:RG  SM:RG  PL:Illumina'

bwa samse reference file.sai file.fastq file_reverse.fastq -f file.sam  -r '@RG        ID:RG  SM:RG  PL:Illumina'</pre>


## picardtools

http://broadinstitute.github.io/picard/

#### CreateSequenceDictionary

* <pre>/usr/local/java/latest/bin/java -Xmx8g  -jar /usr/local/picard-tools-1.83/CreateSequenceDictionary.jar REFERENCE=../Reference.fasta OUTPUT=../Reference.dict</pre>

#### SortSam

* <pre>
/usr/local/java/latest/bin/java -Xmx12g -jar /home/sabotf/sources/picard-tools/SortSam.jar SORT_ORDER=coordinate VALIDATION_STRINGENCY=SILENT INPUT=file.BWASAMPE.sam OUTPUT=file.PICARDTOOLSSORT.bam
</pre>

??Do the createSequenceDictionnary on the reference before??


## samtools

http://samtools.sourceforge.net/

#### samtools index

* <pre>samtools index file.bam</pre>

#### samtools view

* <pre>samtools view -h -b -f=0*02 -o file.SAMTOOLSVIEW-MAPPED.bam file.PICARDTOOLSSORT.bam</pre>

* <pre>samtools view -h -b -F=0*02 -o file.SAMTOOLSVIEW-UNMAPPED.bam file.PICARDTOOLSSORT.bam</pre>

* <pre>samtools view -h -b -F=4 -o file.SAMTOOLSVIEW-MAPPED.bam file.PICARDTOOLSSORT.bam</pre>

* <pre>samtools view -b BCU_EMOSW_5_1_C387VACXX.GATKINDELREALIGNER.bam 'Chr6:1,990,000-2,800,000' > BCU_EMOSW_5_1_C387VACXX.GATKINDELREALIGNER-Chr6:1990000-2800000-msu7.bam</pre>

> h3.  _%{color:#82B6E1} samtools index%_  

> h3.  _%{color:#82B6E1} samtools faidx%_

* <pre>samtools faidx reference.fasta</pre>


## picardToold reorder

http://broadinstitute.github.io/picard/command-line-overview.html#ReorderSam

* <pre>/usr/local/java/latest/bin/java -Xmx12g -jar /home/sabotf/sources/picard-tools/ReorderSam.jar INPUT=20135.SAMTOOLSVIEW-REHEADER.bam OUTPUT=20135.PICARDTOOLSREORDER.bam REFERENCE=Coffea_pseudomolecules.fa
</pre>

Rk: indispensable if you have the error message with gatk realignerTargetCreator
_input file reads and reference have incompatible contigs_


## picardtools AddOrReplaceReadGroups

* <pre>
/usr/local/java/latest/bin/java -Xmx12g -jar /home/sabotf/sources/picard-tools/AddOrReplaceReadGroups.jar INPUT=20135.SAMTOOLSVIEW-MAPPED.bam OUTPUT=20135.PICARDTOOLSADDORREPLACEREADGROUPS.bam RGPL=Illumina RGLB=20135 RGPU=20135 RGSM=20135 CREATE_INDEX=True VALIDATION_STRINGENCY=LENIENT > 20135.PICARDTOOLSADDORREPLACEREADGROUPS.log
</pre>

>RGPL= Read Group Platform (i.e. Illumina)
>RGLB= Read Group Library (i.e. DNA preparation library identity i.e "HG19")
>RGPU= Read Group Platform Unit (i.e Barcode)
>RGSM= Read Group Sample Name (i.e. Sample Name)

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
