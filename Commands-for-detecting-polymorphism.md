***

#### Description 

This page describe a serie of linux commands to detect polymorphism from raw data (fastq files) to polymorphism file (vcf).  

#### Author

| Authors  | Christine Tranchant-Dubreuil  | 
| :------------- | :------------- |
| Research Unit | UMR DIADE   |  
| Institut | <img src="https://www.ird.fr/extension/ird/design/ird/images/picto/logo_ird.png" width=20%>  |

#### Keywords 

#### Date 

07/03/2017

***

##  Getting basic informations about fastq files

### how to get fastq file size 

```ruby
du -sh *fastq 
311M    C3KB2ACXX_5_12_11_debar.fastq
525M    C3KB2ACXX_5_12_12_debar.fastq
```


### sequences number

```ruby
wc -l *.fastq | awk '{ print $2" \t "$1/4}'
C3KB2ACXX_5_12_11_debar.fastq 	 1354891
C3KB2ACXX_5_12_12_debar.fastq 	 2249353
C3KB2ACXX_5_12_1_debar.fastq 	 1231436
C3KB2ACXX_5_12_3_debar.fastq 	 953312
C3KB2ACXX_5_12_7_debar.fastq 	 3144855
C3KB2ACXX_5_13_2_debar.fastq 	 0
```


> Sequence informations with ea-utils 

https://code.google.com/p/ea-utils/

<pre>
fastq-stats -D /data/projects/coffea-can/GBS/ftp.solgenomics.net/mixed_samples/GBS/fastq/C3KB2ACXX_7_10_11_debar.fastq
reads	3139441
len	93
len mean	93.0000
len stdev	0.0000
len min	93
phred	33
window-size	2000000
cycle-max	35
qual min	2
qual max	41
qual mean	35.8426
qual stdev	9.4216
%A	24.5623
%C	26.8162
%G	23.9754
%T	24.4093
%N	0.2367
total bases	291968013

</pre>

<pre>
[tranchant@node12 ~]$ fastq-stats /data/projects/coffea-can/GBS/ftp.solgenomics.net/mixed_samples/GBS/fastq/C3KB2ACXX_7_10_11_debar.fastq 
reads	3139441
len	93
len mean	93.0000
len stdev	0.0000
len min	93
phred	33
window-size	2000000
cycle-max	35
dups	1839623
%dup	58.5972
unique-dup seq	235189
min dup count	2
dup seq 	1	13508	CAGCACGACACTTGTATTGCTCTCCCACAACCCCG
dup seq 	2	13106	CAGCCTAAACCGTGAAAACGGGGTTGTGGGAGAGC
dup seq 	3	7948	CTGCGTTCGGGAAGGATGAATCGCTCCCGAAAAGG
dup seq 	4	7884	CTGCGTCTCTCCCGAGGCCGGGACCTTTTATCATG
dup seq 	5	7839	CAGCATTCCGAGTAACTCCTCAACCGGGAGTTCCA
dup seq 	6	7618	CAGCTACCGCGGCCCCCGCTTCTTCAGGTGGAACT
dup seq 	7	7508	CTGCTGGATTGGCTGTAGGGCTTGCTTCTATTGGA
dup seq 	8	7055	CTGCTGGCACAGAGTTAGCCGATGCTTATTCCCCA
dup seq 	9	5667	CTGCTGAGGGTAATGAAATTATCCGCGAGGCTAGT
dup seq 	10	5577	CAGCGCCCAATACACCGGCAACTCCCATCATATGA
dup mean	8.8219
dup stddev	75.7727
qual min	2
qual max	41
qual mean	35.8426
qual stdev	9.4216
%A	24.5623
%C	26.8162
%G	23.9754
%T	24.4093
%N	0.2367
total bases	291968013
</pre>


<pre>
ls *fastq  | cut -f1 | sed 's/^C/fastq-stats -D C/'  | sh
</pre>

<pre>
cut -f1 C3KB2ACXX_5_CCCA8_debar.fastq.fastq-stats | paste -s - - > all.stats
</pre>

<pre>
awk 'BEGIN { num=0;  }  { num++; if (num == 1) { print FILENAME }  print $NF; if (num == 18) {print "\n"; num=0; } } END {  } ' *stats  |  awk ' BEGIN { RS="\n\n"; ;} { print $1,$3,$4,$5,$6,$7,$8,$9,$10,$11,$12,$13,$14,$15,$16,$17,$18,$19;}' >> all.stats
</pre>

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
