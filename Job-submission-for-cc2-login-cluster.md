![](http://www.southgreen.fr/sites/southgreen.fr/themes/southgreen/logo.png)

***

| Authors  | Sébastien RAVEL  | 
| :------------- | :------------- |
| Research Unit | UMR BGPI   |  
| Institut | <img src="http://printemps-baillarguet.e-monsite.com/medias/images/bgpi.jpg" width=20%>  |

### Description
This page describes how run script on cc2-login cluster

#### _Keywords_ : `qsub, qrsh, job, cc2-login`

#### _Date_ : 02/07/2017


***

## Summary
<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->
- [1 - Use module load](#module-load)
<!-- /TOC -->

***

## How to run correctly Jobs

**!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! WARNING !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!     
Before anything else think about not starting a program on the master node of the cluster: (cf: cc2-admin)**

<a name="module-load"></a>
## 1 - Use Module load

On the cluster the tools do not load by default.    
Each user must "load" programs to use them.     
This system allows you to have different versions of the same tools without creating conflicts.    
The disadvantage is that if you forget to load the module the program does not work ...     
Here are 3 methods to manage modules:

#### A - Load modules by default on connection

Si on utilise souvent le même programme on peux l'ajouter au fichier .bashrc 
Par exemple le programme GIT ou python2.7 que j'utilise souvent:

```bash
gedit /homedir/{YourName}/.bashrc
# Copy/Paste the two lines:
# add module load permanently
module load system/git/2.8.3 system/python/2.7.9
# Save file, quit gedit and actualise connection with: (or kill and open new connection):
source ~/.bashrc
```

h2. B - Chargement avant la soumission du job (avant qsub) (pas bien)

Cette méthode charge les modules avant le qsub.
Il sera **{color:blue}*OBLIGATOIRE*** de mettre le paramètre **{color:blue}_*-V*_** dans le qsub pour passer les modules au nœud de calcul.

<pre><code class="ruby">
# Chargement des modules
module load mpi/openmpi/1.6.5 compiler/gcc/4.9.2 bioinfo/RAxML/8.2.4
# Soumission du job
qsub -V -N raxmlALL -cwd -q long.q -pe parallel_smp 24 ./run_raxml.sh
</code></pre>

h2. C - Chargement dans le script du job (bien)

**{color:blue}*La meilleur méthode*** pour que le job fonctionne. (et oui on oubli toujours de charger avant le qsub....)
C'est simple il suffit de faire charger les modules par le nœud de calcul.
il suffit d'ajouter dans le script.sh le module load avant la commande du programme.
Exemple dans le fichier *_run_raxml.sh_*:
<pre><code class="ruby">
module load mpi/openmpi/1.6.5 compiler/gcc/4.9.2 bioinfo/RAxML/8.1.17
raxmlHPC-PTHREADS -T 24 -n 2241Ortho-82souches -f d -m GTRGAMMA -p 12345 -s /work/sravel/phylogenomique3/raxmlConcat/2241Ortho-82souches.fasta
</code></pre>
<pre><code class="ruby">
# Soumission du job
qsub -V -N raxmlALL -cwd -q long.q -pe parallel_smp 24 ./run_raxml.sh
</code></pre>
PS: laisser l'argument -V dans vos job, car parfois il est nécessaire malgré le chargement des modules dans le script.

h1. 2 - Soumission d'un Jobs

h2. A - En mode qsub

Pour soumettre un job il faut utiliser la commander *qsub*
<pre><code class="ruby">
# Pour un job normal
qsub -V -N NomJob -cwd -q long.q script.sh

# exemple si la commande du programme est dans un script.sh (ici run_Lorma.sh)
qsub -V -N Lorma -cwd -q long.q run_Lorma.sh

# OU on peut lancer directement la commande ( à éviter car pas de trace des paramettres)
qsub -V -N Lorma -cwd -q long.q /work/chabannes/lorma.sh -s /work/chabannes/MinION/pENTR1A_Minion_Sanger/eBSMYV_29H14_SeqMinion2D_pENTR1A_SeqSanger_pENTR1A_SeqSangerBAC29H14.fasta
</code></pre>

Avec les arguments suivants:

|_\2. Arguments soumission Jobs|
|=.*-i file*|<. Utiliser fichier comme entrée standard pour ce travail|
|=.*-o file*|<. Mettre la sortie standard du job dans un fichier (ce qui doit s'afficher dans le terminal)|
|=.*-e file*|<. Mettre la sortie d'erreur standard du job dans le fichier (quand retourne erreur)|
|=.*-N name*|<. Nomme le job pour les fichiers de sortie (remplace STDIN par défaut)|
|=.*-cwd*|<. Utilise le répertoire de travail courant pour l'entrée et la sortie, plutôt que /homedir/username/|
|=.*-q queue*|<. Spécifie une file d'attente particulière|
|=.*-M my address@work*|<. Reçevoir par mail les infos sur les job:
                           *-m beas*: permet de sélectionner les événements à recevoir:
                                   -b: averti au début 
                                   -e: fin du job 
                                   -a: job interrompu 
                                   -s: job suspendu|
|-l mem_free=nG|Demande "n" Go de RAM pour le job (voir ci-dessous)|
|-pe parallel_smp n|Demande "n" threads pour le job (voir ci-dessous)|

h2. B - En mode qrsh

Il existe un méthode pour ne pas lancer des tests sur le nœud maître:
Demander un *job interactif*
Ce type de job apporte des avantages mais aussi des inconvénients:
* avantages: permet de tester les scripts pour débugger les programmes
* inconvénients: le job et tuer si le terminal et fermé

Il faut donc l'utiliser UNIQUEMENT pour le debug.

La commande est similaire au *qrsh* et prend au minimum l'argument -q:

<pre><code class="ruby">
# Pour un job interactif
qrsh -q normal.q
</code></pre>
On peux demander plus de ressource sur un _qrsh_ (cf ci-dessous)

h1. 3 - Connaître les ressources à demander:

En informatique il existe 2 types de ressources pour faire tournée un programme/
* Le CPU / Thread
* La RAM

Le CPU correspond au nombre de cœur d'une machine, et chaque cœur se divise en threads.
Un programme utilise du CPU quand il à besoin de faire beaucoup de calculs.

La RAM, exprimer en Go ou To correspond à la mémoire active de l'ordinateur. Elle permet de précharger les informations pour effectuer les calcul plus rapidement.
(Le temps d'accès est beaucoup plus rapide que de lire sur le disque)
Un programme qui doit charger des fichiers en mémoire utilise donc plus de RAM

Une fois cette théorie comprise on peux voir dans le programmes des paramètres tels
* CPU
* thread
* java -Xmx18G
* ...

Ce sont ces fameux paramètres pour augmenter la puissance de calcul.

Sur le Cluster les ressources disponible sont assez importante:

|_. queue |_. NB Threads |_. NB RAM |
|_.  long.q et normal.q | 48 | 200Go |
|_.  bigmem.q | 96 | 2.6To |

h1. 4 - Ressources des jobs

Par défauts un job utilise 1 thread et 10Go de RAM

<pre><code class="ruby">
# Pour un job normal
qsub -V -N NomJob -cwd -q long.q script.sh
</code></pre>
pour booster les job il faut donc demander plus de ressources.

h2. A - Demander plus de RAM

<pre><code class="ruby">
# Pour un job avec 20Go de RAM:
qsub -V -N NomJob -cwd -q long.q -l mem_free=20G script.sh
</code></pre>

h2. B - Demander plus de Threads

<pre><code class="ruby">
# Pour un job en parallele avec 24 threads:
qsub -V -N NomJob -cwd -q long.q -pe parallel_smp 24 script.sh
</code></pre>

h1. 5 - Obtenir des informations sur les jobs en cours

|_\2. Status des Jobs|
|=.*qstat*|<. Affiche l'état de tous les jobs|
|=.*qstat -f*|<. Affiche l'état de toutes les files d'attente (longue liste)|
|=.*qstat -u "**"|<. Affiche l'état de tous les jobs appartenant à tous les utilisateurs|
|=.*qstat -g c*|<. Ressources disponibles|
|=.*qstat -j jobid*|<. Affiche l'état d'un jobs particulier (jobid = 1ère colonne du qstat)|


pour avoir le nom complet des jobs qui tournent: (merci Pierre)

<pre><code class="ruby">
qstat -xml | tr '\n' ' ' | sed 's#<job_list[^>]*>#\n#g'   | sed 's#<[^>]*>##g' | grep " " | column -t
</code></pre>

h1. 6 - Suppression de job

<pre><code class="ruby">
# suppression d'un seul job
qdel jobID

# supprimer de multiple jobs:
qdel echo `seq -f "%.0f" 876775 876778`
# ou 876775 et le numéro du 1er job à supprimer et 876778 le dernier
</code></pre>

h1. 7 - Plus d'infos

visiter le site suivant:
http://cc.in2p3.fr/docenligne/1007
