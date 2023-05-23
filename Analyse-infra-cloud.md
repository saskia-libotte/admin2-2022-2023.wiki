### Auteur ✍️ 
Saskia Libotte

### Groupe 👥 
2TM-MES-2
 
# 1. Identification des fonctionnalités depuis le cahier des charges : 
---------------------------------------------------------------------------------------------------------------

* L’infrastructure réseaux doit être basée sur des containers Docker. 
* L'hébergement de celle-ci doit se faire dans le Cloud. 
* La migration de celle-ci doit être facile(quelques étapes et quelques commandes).
* Le développement durable est une valeur forte.
 
# 2. Identification des besoins techniques : 
---------------------------------------------------------------------------------------------------------------
Pour répondre aux besoins il faudra tout d'abord "dockeriser" tous les services nécessaires à la mise en place de l'infrastructure réseaux: dns, serveur mail, serveur web, intranet, …
Ensuite les héberger dans le Cloud et les mettre en relation.

# 3. Choix de l'achitecture :
---------------------------------------------------------------------------------------------------------------
## 3.1. Discussion des alternatives possibles [^1]
Lorsqu’on parle de cloud, il faut faire la distinction entre 4 types de cloud, le cloud public, le cloud privé, le cloud hybride (au moins une partie privée et une partie publique) et le multicloud. <br>
* Le cloud public consiste souvent en des services d’infrastructure informatique fournis qui n'appartiennent pas à l’utilisateur final. <br>
* Le cloud privé lui est l’opposé du premier. (même si on distingue deux catégories différentes ici aussi entre le cloud privé géré qui lui est créé et utilisé par le client mais déployé, configuré et géré par un fournisseur. Et le cloud dédié qui permet quant à lui de déployer un cloud spécialisé dans un cloud public ). <br>
* Le cloud hybride qui est un environnement unique créé à partir de plusieurs environnements cloud, par exemple au moins un cloud privé et au moins un cloud public, au moins deux clouds privés, etc... <br>
* Le multicloud lui s’appuie sur plusieurs services cloud et sur plusieurs fournisseurs cloud. Les clouds hybrides sont des multiclouds mais la réciproque n’est pas vraie. [^7]<br>

Le cloud offre un service de serveur virtuel (VPS) qui permet d'avoir une machine virtuelle sur laquelle nous pouvons déployer et gérer nos conteneurs et notre infrastructure mais aussi des CaaS qui permettent de déployer directement nos conteneurs et ils seront gérés par le fournisseur du service CaaS. [^8] <br> 
| solution      | avantage(s)        | inconvénient(s)  |
| ------------- |:-------------:     | -----:|
| VPS           | environement personalisable | plus de travail de maintenance et de configuration/ scalabilité moins élevé/ paie une ressource fixe |
| CaaS |   scalabilité et disponinbilité élevé/ gestion automatisée/ paie la ressource utilisée |   moins personalisable |

## 3.2. Justification du choix posé
Le CaaS offre de nombreux avantages qui sont très important pour l'entreprise Woodytoys : <br>
* Portabilité : étant totalement autonomes pour leur exécution, les conteneurs peuvent être déployés dans différents environnements. <br>
* Evolutivité : on peut multiplier un même conteneurs dans un même cluster. Ou diminuer le coût en limitant le besoin au strict nécessaire. <br>
* Efficacité : les conteneurs demandent moins de ressources que les  VPS car ils sont totalement autonomes pour leur exécution, contrairement au VPS. <br>
* Sécurité : les conteneurs étant isolés les un des autres, si l’un est attaqué il n’affectera pas les autres. Et il est facile de recréer un nouveau conteneur qui prendra le relais. <br>
* Vitesse : les conteneurs sont nettement plus rapides au démarrage et à l’arrêt que les vps. Ce qui rend le développement, l'exploitation et l'expérience utilisateur plus rapides <br>

CaaS sur le cloud public est donc la meilleure solution au niveau prix, infrastructure, gestion et sécurité. 

## 3.3. Traduction du choix d'architecture en schéma réseau
(voir l'onglet schéma infra ) 

# 4. Choix des solutions d'hébergement : 
---------------------------------------------------------------------------------------------------------------
## 4.1 Détermination des criteres des choix en regarde des besoins
Au vu des besoins du client et du point 3, nous avons décidé de nous diriger vers un service d’hébergement Cloud de container. Nous parlerons donc ici des différents fournisseurs de service CaaS (hébergement de conteneurs sur le cloud public) qui sont des services de conteneurs entièrement géré qui permet aux utilisateurs de déployer rapidement des conteneurs.  

## 4.2 Identification des solutions possibles [^2]
-  Azure Container Instances
   - Service fournit par Microsoft Azure
   - Temps de démarrage de conteneur rapides
   - Capacités de mise à l'échelle automatiquement
   - Facturation à la seconde
   - Très bon niveau de sécurité
   - Ne convient pas au grand infrastructure

- Amazon Elastic Container Service
   - Service frounit par Amazone web service
   - Capacités de mise à l'échelle automatiquement
   - Load-balancer intégré 
   - Offre beaucoup d'option pour la mise en réseau de conteneurs
   - Facturation la moins élevé du marché 
   - Convient pas au grand infrastructure

- Heroku Container Registry & Runtime
   - Service fournit par Heroku
   - Capacités de mise à l'échelle automatiquement
   - S'intègre facilement à d'autres services Heroku tels que Heroku Postgres et Redis.
   - Moins flexible que les concurrents
   - Ne convient pas au grand infrastructure


## 4.3 Classification des solutions identifiées en regard des critères, sur base d'éléments factuels références
Le service ECS d'aws offre plus de possibilités réseaux et une meilleur tarification. ECS offre plus de possibilités de load balancer. Et les clusters sont exécutés sous VPC chez ECS et VNET chez ACI[^3]. Néanmoins Azure offre plus de sécurité, un documentation très claire dans différentes langue, un service réseaux proches de celui de ECS et est plus transparent sur le développement durable et ses aspirations dans le domaine que aws [^4][^5]. 

## 4.4 Présentation du choix et justification de la solution séléctionée
Le choix entre Azure Container Instances et Amazon Elastic Container Service est difficile car la différence de service est extrêmement minime (Heroku étant moins bon sur le plan flexibilité). Les deux offrent des services clés similaires comme le déploiement rapide, la sécurité, la gestion automatique des ressources et la facturation à l'utilisation des ressources. Néanmoins Azure Container Instances est plus transparent sur le développement durable et les perspectives pour le future et en tant qu'étudiants nous disposons de remises et gratuités sur le cloud Azure. Cela ne constitue pas une raison de trancher entre de service mais lorsqu'ils sont similaire et ces deux critères peuvent entrer en jeu .
# 5. Sources

---------------------------------------------------------------------------------------------------------------
* [^1] : [vm vs container](https://www.youtube.com/watch?v=eyNBf1sqdBQ) version du 28 décembre 2022, consulté le 17 Mars
* [^2] : [piste d'hébergement](https://moodle.ephec.be/course/view.php?id=12127) version 2023, consulté le 17 Mars
* [^3] : [azure vs aws](https://synergetics1.wordpress.com/2022/05/11/azure-container-apps-compared-with-aws-elastic-container-service/) version du 11 mai 2022, consulté le 17 Mars
* [^4] : [développement durable](https://www.padok.fr/blog/cloud-infrastructure-responsable#Azure) version du 04 aout 2022, consulté le 17 Mars
* [^5] : [aspirations d'azure](https://azure.microsoft.com/en-us/blog/how-microsoft-measures-datacenter-water-and-energy-use-to-improve-azure-cloud-sustainability/) version du 22 avril 2022, consulté le 17 Mars 
* [^6] : [github educational](https://azure.microsoft.com/fr-fr/free/students/?WT.mc_id=academic-9938-cxa) version du 2023, consulté le 17 Mars
* [^7] : [Types de cloud computing](https://www.redhat.com/fr/topics/cloud-computing/public-cloud-vs-private-cloud-and-hybrid-cloud) version du 15 mars 2018, consulté le 17 Mars
* [^8] : [Le CaaS, qu'est-ce que c'est ?](https://www.redhat.com/fr/topics/cloud-computing/what-is-caas) version du 22 janvier 2020, consulté le 17 Mars