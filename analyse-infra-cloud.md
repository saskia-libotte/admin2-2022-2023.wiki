### Auteur ✍️ 
Saskia Libotte

### Groupe 👥 
2TM-MES-2
 
# 1. Identification des fonctionnalités depuis le cahier des charges : 
---------------------------------------------------------------------------------------------------------------

* L’infrastructure réseaux doit être basée sur des containers Docker. 
* L'hébergement de celle-ci doit se faire sur dans le Cloud. 
* La migration de celle-ci doit être facile.
* Le développement durable est une valeur forte.
 
# 2. Identification des besoins techniques : 
---------------------------------------------------------------------------------------------------------------
Pour répondre aux besoins il faudra tout d'abord "dockeriser" tous les services nécessaires à la mise en place de l'infrastructure réseaux: dns, serveur mail, serveur web, intranet, …
Ensuite les héberger dans le Cloud et les mettre en relation comme cela est défini dans le schéma.(TO DO : lien vers shcéma)  

# 3. Choix de l'achitecture :
---------------------------------------------------------------------------------------------------------------
## 3.1. Discussion des alternatives possibles: [^1]
Nous avons choisi de nous focaliser sur deux services différents qui sont les VPS et les services d'hébergement Cloud des containers.<br>
1. VPS : <br>

Les VPS (Virtual Private Servers) sont des machines virtuelles hébergées par un tiers ou sur nos propres serveurs physiques. Ils permettent d’installer plusieurs serveurs virtuels sur une machine physique afin d’utiliser un maximum de ressources.<br>

2. Service hébergement Cloud<br>

Les services d’hébergement Cloud eux permettent d’héberger directement le container dans le Cloud sans passer par un vps. 

3. Comparatifs

| solution      | avantage(s)        | inconvénient(s)  |
| ------------- |:-------------:     | -----:|
| VPS           | environement personalisable | plus de travail de maintenance et de configuration/ scalabilité moins élevé |
| Service hébergement Cloud  |   scalabilité et disponinbilité élevé/ gestion automatisée  |   moins personalisable |

## 3.2 Traduction du choix d'architecture en schéma réseau 

# 4. Choix des solutions d'hébergement : 
---------------------------------------------------------------------------------------------------------------
## 4.1 Détermination des criteres des choix en regarde des besoins
Au vu des besoins du client au point 1 et du comparatifs, nous avons décidé de nous diriger vers un service d’hébergement Cloud de container. 

## 4.2 Identification des solutions possibles
Les solutions possibles et les plus plébiscitées sont le service Elastic Container Service (ECS) d’AWS et Azure Container Instances (ACI) de Microsof[^2]. 

## classification des solutions identifiées en regard des critères, sur base d'éléments factuels références

## Présentation du choix et justification de la solution séléctionée
 
# 5. Synthèse de la solution finale et de son architecture: 
(desription de l'ensemble et identification des éléments importants de l'infrastructure

# 6. Sources
* [^1] : [vm vs container](https://www.youtube.com/watch?v=eyNBf1sqdBQ)
* [^2] : [azure vs aws](https://synergetics1.wordpress.com/2022/05/11/azure-container-apps-compared-with-aws-elastic-container-service/)
