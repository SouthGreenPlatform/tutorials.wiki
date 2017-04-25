<a name="module1-intro"></a>
##  Module 1 : Introduction Docker 

### build 
* developer workflows -> production et compilation image (DEV)
* outil : Docker toolbox

### ship 
* registry services: transport et stockage des images produites pendant la phase de dev
* outil : 
> ** Docker Hub **
 <=> "github" docker = plateforme mutualisée en ligne de reference https://hub.docker.com/
> ** Docker Trusted Registry ** 
avec interface (commerciale)
> ** Docker Registry open source ** 
version gratuite sans interface

### run en envt dev ou prod : gestion des dockers
* ** docker cloud ** (plateforme en ligne payante ) qui permet de deployer les conteners crées
* ** docker Universal Control Plane ** / Docker data center

> toutes ces couches s appuient sur le Docker Engine


===> mettre image

* Docker Toolbox
> pour Mac et windows (pas demon natif comme sous linux), permet de faire tourner le demon docker qui va tourner dans une machine virtuelle linux (virtual box) <-> engine docker

> * Docker Engine
> * Docker Compose
> * Docker Swarm (partie cluster)
> * Docker Client 
> * Kitematic : outil graphique  - pas interessant  


* Docker Ship

> stocke image sous cloud ou sur son propre réseau/registry
> partie commerciale 
--> interface web 
--> gestion utilisateur avec accès 

* Docker Run
> deploiement sur cloud, vm ou hybrides





***

<a name="module1-intro"></a>
##  Module 2 : 

#### Docker Engine

Program that enables containers to be distribued and run

Several natives fonctionalities 

* NAMESPACES : isolation ps et syst fichiers

* CGROUPS : mesurer et limiter utilisation ressources + donner accès à des periphériques

* Regles IPTABLES : communication entre containers sur meme hote + comm entre containers et exterieur

Archi client / server

* Docker Containers and Images

* Registry and repository
image

* Docker orchestration

3 outils 
- Docker Machine : provisionne hotes dockers et installer Docker engine dessus 
- Docker Compose : pour creer et gerer applications multi containers
- Docker Engine swarm mode : pour creer des clusters dans la version Engine facilement en 3 commandes

<a name="sample-from-vcf-gatk"></a>
## blablabla

#### blabla


<a name="sample-from-vcf-gatk"></a>
## blablabla

#### Checking Client and Daemon version

Run

```ruby
docker version
Version 1.12
```