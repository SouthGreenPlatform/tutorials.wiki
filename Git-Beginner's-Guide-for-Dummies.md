##### Author(s) : Christine Tranchant-Dubreuil UMR DIADE <img src="https://www.ird.fr/extension/ird/design/ird/images/picto/logo_ird.png" width=10%>
##### Description : A simple guide for getting started with git.
##### Keywords : git
##### Date : 06/03/2017

***

## Summary

<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->

- [clone ](#Clone et Branches)
- [blablablabla](#bla)

<!-- /TOC -->

***

## clone & branch

### Pour cloner le repertoire à partir de github

` git clone https://github.com/SouthGreenPlatform/TOGGLE-DEV.git /Path/to/new/directory `

### branch ?

Pour lister les branches locales (branche où on est apparait avec une *)

` git branch `

Pour lister les branches distantes

 ` git branch -r `

Pour ajouter un fichier au dépot git local

` git add nom_fichier
git commit -m "message" nom_fichier
git push dépôt branche `


## RECUPERER UNE BRANCHE DISTANTE EN LOCALE+ 

Pour recuperer une branche distante et la creer en locale si elle n existe pas encore en locale - METHODE 1

` git checkout nom_branche_distante
git pull https://github.com/SouthGreenPlatform/TOGGLE-DEV.git nom_branche_distante `

Pour recuperer une branche distante et la creer en locale - METHODE 2

` git branch nom_branche_distante
git pull https://github.com/SouthGreenPlatform/TOGGLE-DEV.git nom_branche_distante
git checkout nom_branche_distante `

##  +CREER UNE NOUVELLE BRANCHE EN LOCALE PUIS LA TRANSFERER SUR LE SERVEUR DISTANT+

* Pour créer sur une branche 
` git branch nom_branche `

* Pour se déplacer sur la branche
` git checkout nom_branche `

* Apres modification d'un fichier faire un commit
` git commit -m "mon commentaire" `

* Apres push sur le serveur distant de la branche locale
` git push https://github.com/SouthGreenPlatform/TOGGLE-DEV.git nom_branche `

##  +FUSIONNER UNE BRANCHE (ex: pairanalysisArchitecture) AVEC UNE AUTRE BRANCHE (ex: master)+

* Sélectionner la branche avec laquelle on va fusionner
` git checkout master `

* Rapatrier la dernière version du serveur distant en local
` git pull https://github.com/SouthGreenPlatform/TOGGLE-DEV.git master `

* Faire le merge en local avec la branche master
` git merge pairanalysisArchitecture `

* Verifier que le merge n a pas de soucis 
` git status `

* Faire le commit en local
` git commit -m "Merge de la branche pairanalysisArchitecture" -a `

* Transferer le merge local sur le serveur distant
` git push https://github.com/SouthGreenPlatform/TOGGLE-DEV.git master `

##  +SUPPRIMER UNE BRANCHE+

* 1 - à distance : ` git push https://github.com/SouthGreenPlatform/TOGGLE-DEV.git :nom_branche_a_suppr `

* 2 - en local : ` git branch nom-branche_a_suppr -d `

##  +REVENIR AU COMMIT PRECEDENT SANS PERDRE LE TRAVAIL FAIT (genre je me suis gourré j'ai commité au mauvais endroit)+

* On commence par créer la branche correcte
` git branch readDir `
* On se déplace dessus
` git checkout readDir `
* On pousse sur le répertoire 
` git push https://github.com/SouthGreenPlatform/TOGGLE-DEV.git readDir `
* On revient sur la branche initiale
` git checkout dev `
* On revient sur le commit (le numéro est donné sur la sortie terminale du commit)
` git revert d10a97d `
* On push sur le github
` git push `
* On revient sur sa branche
` git checkout readDir `


 
##  +DIVERSES COMMANDES+

* Pour avoir le statut (modified/untracked) de tous les fichiers ou un fichier entre le repertoire local et courant
` git status `

* Pour avoir le log des commits de tous les fichiers ou un fichier
` git log `

* Pour avoir un log plus zoli

` git log --graph --pretty=format:'%C(red)%h%Creset -%C(yellow)%d%Creset %s %C(green)(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit `

* Pour mettre la commande du dessus en alias dans git (exemple avec git lg)

` git config --global alias.lg "log --color --graph --pretty=format:'%C(red)%h%Creset -%C(yellow)%d%Creset %s %C(green)(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit" `

* pour virer un fichier du git quand il est trop gros (et qu'on ne peut plus pusher)

` git filter-branch --index-filter 'git rm --cached --ignore-unmatch DATA/expectedData/snpEffdata/MSU6.1/sequences.fa' --prune-empty --tag-name-filter cat -- --all `

## Docs: 
> https://ccwiki.in2p3.fr/developpements:formation:git
> http://www.moussu.fr/git/