![](http://www.southgreen.fr/sites/southgreen.fr/themes/southgreen/logo.png)

***

### Description 

This page describes ...

We need, in this tutorial:
* 
*

### Author(s)

| Authors  | Christine Tranchant-Dubreuil  | 
| :------------- | :------------- |
| Research Unit | UMR DIADE   |  
| Institut | <img src="https://www.ird.fr/extension/ird/design/ird/images/picto/logo_ird.png" width=20%>  |

### Keywords 
 `Docker`

### Files format


### Date 
25/04/2017

***

## Summary

<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->

<!-- - [Extracting list of samples from a vcf file with `grep`and `cut`commands](#sample-list)
- [Extracting a subset of samples from a multigenome vcf file with `GATK selectVariants`](#sample-from-vcf-gatk)
- [Extracting a subset of samples from a multigenome vcf file with `bcftools`](#sample-from-vcf-bcftools)
- [Calculating the nucleotide diversity from a vcf file with `vcftools`](#calculating-pi)
-->


<!-- /TOC -->

* Module 1 : introduction Docker 
> build / developer workflows -> production et compilation image (DEV)
outil : Docker toolbox

> ship / registry services: trancsport et stovkage image
stockage images produites pendant la phase de dev
outil : 
- Docker Hub = "github" docker = plateforme mutualisée en ligne de reference https://hub.docker.com/
- Docker Trusted Registry avec interface (commerciale)
- Registry open souce de Docker sans interface

> run en envt dev ou prod : gestion des dockers
- docker cloud (plateforme en ligne payante ) qui permet de deployer les conteners crées
- docker Universal Control Plane / Docker data center


***

<a name="sample-list"></a>
## blablabla
one line with all samples 

```ruby
grep "#CHROM" output | cut -f 10- 
```

one line by sample


<a name="sample-from-vcf-gatk"></a>
## blablabla

#### blabla