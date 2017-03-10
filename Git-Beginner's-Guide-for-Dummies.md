![](http://www.southgreen.fr/sites/southgreen.fr/themes/southgreen/logo.png)

***

### Description 

This page describes describes the main commands you need in order to use Git. 

### Author(s)

| Authors  | Christine Tranchant-Dubreuil  | 
| :------------- | :------------- |
| Research Unit | UMR DIADE   |  
| Institut | <img src="https://www.ird.fr/extension/ird/design/ird/images/picto/logo_ird.png" width=20%>  |

### Keywords 
git

### Date 
10/03/2017

***

## Summary

<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Download the repository using the `git clone`command](#clone)
- [Update the downloaded repository using the `git pull` command](#pull)
- [Add a file, commit and pull with `git add`, `git commit` and `git pull`](#file-add)
- [Remove a file using `git rm`](#file-add)
- [Branching](#branch)

<!-- /TOC -->

***

<a name="clone"></a>
## Download the repository using the `git clone`command

```ruby
 git clone https://github.com/SouthGreenPlatform/TOGGLE-DEV.git <directory name>
```

```ruby
#Example
[tranchant@master0 TOGGLE-ON-THE-FLY]$ git clone https://github.com/SouthGreenPlatform/TOGGLE-DEV.git .
Cloning into '.'...
remote: Counting objects: 7945, done.
remote: Compressing objects: 100% (124/124), done.
remote: Total 7945 (delta 78), reused 0 (delta 0), pack-reused 7820
Receiving objects: 100% (7945/7945), 170.06 MiB | 23.03 MiB/s, done.
Resolving deltas: 100% (5503/5503), done.
Checking out files: 100% (364/364), done.
```

<a name="pull"></a>
## Update the downloaded repository using the `git pull` command

update your copy of repository with the version on remote server

```ruby
 git pull https://github.com/SouthGreenPlatform/TOGGLE-DEV.git <branch name>
````

```smalltalk
#Example
[tranchant@master0 TOGGLE-ON-THE-FLY]$ git pull https://github.com/SouthGreenPlatform/TOGGLE-DEV.git  master
From https://github.com/SouthGreenPlatform/TOGGLE-DEV
 * branch            master     -> FETCH_HEAD
Already up-to-date.
```


<a name="file-add"></a>
## Add a file, commit and pull with `git add`, `git commit` and `git pull`

Don't forget to pull to download the latest changes before pushing

#### To add a file (a change) to your local index with `git add`

```ruby
git add <filename>
```

#### To actually commit these changes with `git commit` 

```ruby
git commit -m "message" <file name>
```

#### To send those changes to your remote repository with `git pull` 
```ruby
git push https://github.com/SouthGreenPlatform/TOGGLE-DEV.git <branch_name> 
```

Example
```smalltalk
[tranchant@master0 TOGGLE-ON-THE-FLY]$ git add update.txt

[tranchant@master0 TOGGLE-ON-THE-FLY]$ git commit -m "Adding update.txt file" update.txt
[master ebb0a1c] Adding update.txt file
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 update.txt

[tranchant@master0 TOGGLE-ON-THE-FLY]$ git push https://github.com/SouthGreenPlatform/TOGGLE-DEV.git master
Counting objects: 3, done.
Delta compression using up to 16 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 271 bytes | 0 bytes/s, done.
Total 2 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local objects.
To https://github.com/SouthGreenPlatform/TOGGLE-DEV.git
   fec3a1f..ebb0a1c  master -> master

```

<a name="file-rm"></a>
## Remove a file using `git rm`
```ruby
git rm <file name>
```

```smalltalk
[tranchant@master0 TOGGLE-ON-THE-FLY]$ git rm update.txt
rm 'update.txt'

[tranchant@master0 TOGGLE-ON-THE-FLY]$ git commit -m "Remove update.txt file" update.txt
[master 9fa50b4] Remove update.txt file
 1 file changed, 0 insertions(+), 0 deletions(-)
 delete mode 100644 update.txt

[tranchant@master0 TOGGLE-ON-THE-FLY]$ git push https://github.com/SouthGreenPlatform/TOGGLE-DEV.git master 
Counting objects: 3, done.
Delta compression using up to 16 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 236 bytes | 0 bytes/s, done.
Total 2 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local objects.
To https://github.com/SouthGreenPlatform/TOGGLE-DEV.git
   ebb0a1c..9fa50b4  master -> master

```

<a name="branch"></a>
## Branching 

Branches are used to develop new features or modify codes isolated from each other. The _master_ branch is the "default" branch when a repository is created. Use other branches for development and merge them back to the master branch.


#### View all branches that were ever checked out on your local copy using ` git branch `

```ruby
git branch -r
```

```smalltalk
[tranchant@master0 TOGGLE-ON-THE-FLY]$ git branch
* master
```

#### View all distant branches using ` git branch `

```ruby
git branch -r
```

```smalltalk
[tranchant@master0 TOGGLE-ON-THE-FLY]$ git branch -r
  origin/HEAD -> origin/master
  origin/master
  origin/picardtools-samtofastq
  origin/samtoolsBlocks
  origin/structuralVariant
  origin/tgicl
  origin/transabyss
  origin/trinity
```smalltalk

### Create your own branch on your local copy then transfer it on remote server

Pour créer sur une branche 

` git branch nom_branche `

Pour se déplacer sur la branche

` git checkout nom_branche `

Apres modification d'un fichier faire un commit

` git commit -m "mon commentaire" `

Apres push sur le serveur distant de la branche locale

` git push https://github.com/SouthGreenPlatform/TOGGLE-DEV.git nom_branche `

You can view all branches that were ever checked out on your local copy using







## Récuperer une branche distante en locale

Pour recuperer une branche distante et la creer en locale si elle n existe pas encore en locale - METHODE 1

` git checkout nom_branche_distante
git pull https://github.com/SouthGreenPlatform/TOGGLE-DEV.git nom_branche_distante `

Pour récuperer une branche distante et la créer en locale - METHODE 2

` git branch nom_branche_distante
git pull https://github.com/SouthGreenPlatform/TOGGLE-DEV.git nom_branche_distante
git checkout nom_branche_distante `


##  Fusionner une branche (ex: pairanalysisArchitecture) avec une autre branche (ex: master)

Sélectionner la branche avec laquelle on va fusionner

` git checkout master `

Rapatrier la dernière version du serveur distant en local

` git pull https://github.com/SouthGreenPlatform/TOGGLE-DEV.git master `

Faire le merge en local avec la branche master

` git merge pairanalysisArchitecture `

Verifier que le merge n a pas de soucis 

` git status `

Faire le commit en local

` git commit -m "Merge de la branche pairanalysisArchitecture" -a `

Transferer le merge local sur le serveur distant

` git push https://github.com/SouthGreenPlatform/TOGGLE-DEV.git master `


## Supprimer une branche 

1 - à distance

` git push https://github.com/SouthGreenPlatform/TOGGLE-DEV.git :nom_branche_a_suppr `

2 - en local

 ` git branch nom-branche_a_suppr -d `

##  Revenir au commit précédent sans perdre le travail fait (genre je me suis gourré j'ai commité au mauvais endroit)

On commence par créer la branche correcte

` git branch readDir `

On se déplace dessus

` git checkout readDir `

On pousse sur le répertoire 

` git push https://github.com/SouthGreenPlatform/TOGGLE-DEV.git readDir `

On revient sur la branche initiale

` git checkout dev `

On revient sur le commit (le numéro est donné sur la sortie terminale du commit)

` git revert d10a97d `

On push sur le github

` git push `

On revient sur sa branche

` git checkout readDir `


 
##  +DIVERSES COMMANDES+

Pour avoir le statut (modified/untracked) de tous les fichiers ou un fichier entre le repertoire local et courant

` git status `

Pour avoir le log des commits de tous les fichiers ou un fichier

` git log `

Pour avoir un log plus zoli

` git log --graph --pretty=format:'%C(red)%h%Creset -%C(yellow)%d%Creset %s %C(green)(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit `

Pour mettre la commande du dessus en alias dans git (exemple avec git lg)

` git config --global alias.lg "log --color --graph --pretty=format:'%C(red)%h%Creset -%C(yellow)%d%Creset %s %C(green)(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit" `

* pour virer un fichier du git quand il est trop gros (et qu'on ne peut plus pusher)

` git filter-branch --index-filter 'git rm --cached --ignore-unmatch DATA/expectedData/snpEffdata/MSU6.1/sequences.fa' --prune-empty --tag-name-filter cat -- --all `

## Docs: 
> https://ccwiki.in2p3.fr/developpements:formation:git
> http://www.moussu.fr/git/