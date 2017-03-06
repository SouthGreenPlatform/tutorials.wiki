##### Author(s) : Christine Tranchant-Dubreuil (UMR DIADE - IRD)
##### Description :
##### Keywords : gatk
##### Date : 06/03/2017

***

### Summary

<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->

- [How to extract subset of samples from multigenome vcf file](#example)

<!-- /TOC -->

***

### How to extract subset of samples from a vcf file with many samples ?

* Select two samples out of a vcf with many samples

`     java -Xmx12g -jar /usr/local/gatk-3.6/GenomeAnalysisTK.jar -T SelectVariants -R reference.fa -V inputFileName.vcf -o outputFilename.vcf -sn sample1 -sn sample2
`

###### Note 1 : if you get the following error message ( Fasta dict file ... for reference ... does not exist ), please see https://www.broadinstitute.org/gatk/guide/article?id=1601 for help creating in.

###### Note 2 : https://software.broadinstitute.org/gatk/documentation/tooldocs/current/org_broadinstitute_gatk_tools_walkers_variantutils_SelectVariants.php

* Select two samples out of a vcf with many samples