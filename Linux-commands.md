![](http://www.southgreen.fr/sites/southgreen.fr/themes/southgreen/logo.png)

***

| Authors  | Christine Tranchant-Dubreuil  | 
| :------------- | :------------- |
| Research Unit | UMR DIADE   |  
| Institut | <img src="https://www.ird.fr/extension/ird/design/ird/images/picto/logo_ird.png" width=20%>  |

### Description
This page describes some linux commands

#### _Keywords_ : `find`

#### _Date_ : 02/07/2017


***

## Summary

<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->
- [List empty directory](#empty-list)
<!-- /TOC -->

***

<a name="empty-directory"></a>
## List empty directory with `find` commands

* Find the empty directory
 
```ruby
[durreuic@cobalt174 output]$ find . -type d -empty 
./GL/2_bwaSampe
./GL/1_bwaAln
./GG/2_bwaSampe
```
* Check that the directory are empty with `xargs`

```ruby
[durreuic@cobalt174 output]$ find . -type d -empty | xargs ls
./FR/1_bwaAln:

./FR/2_bwaSampe:

./FS/1_bwaAln:
```

###### Nb : xargs is a command on Unix used to execute command lines from standard input. Commands such as grep and awk can accept the standard input as a parameter, or argument by using a pipe. However, others such as cp a disregard the standard input stream and rely solely on the arguments found after the command. 

