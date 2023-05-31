# Projet d'Administration système et réseaux II 2022-2023

## Groupe:
2TM-MES-2

## Membre du groupe:
Pauline Vanderhulst<br>
Saskia Libotte<br>
Simon Nolf<br>


## Organisation 

En ce qui concerne l'organisation du projet, nous travaillions quotidiennement de 9h30 au moins jusqu'à 18h30, et souvent nous reprenions de 20h à 22h30. Nous nous réunissions chaque jour à l'Ephec ou dans le kot de Pauline car nous trouvions plus facile de travailler en étant ensemble physiquement. La raison pour laquelle nous préférions nous voir en personne était que nous avions nos trois ordinateurs allumés et chacun ne travaillait pas nécessairement sur son propre PC. Nous avions convenu que l'ordinateur de Saskia serait utilisé pour rédiger sur le Wiki, tandis que les deux autres ordinateurs seraient utilisés pour effectuer des configurations sur le VPS. 
Cela explique le faible nombre de commits pour le code de la part de Saskia, et inversement le faible nombre d'éditions du le wiki pour Pauline et Simon.

## Commandes utiles 

* Démarrer les services spécifiés dans le fichier docker-compose.yml : ```docker-compose up -d```<br>
* Consulter les log d'un conteneur qui tourne : `docker logs <container-name>` <br>
* Voir tout les conteneurs : `docker ps -a` <br>
* Rentrer dans le conteneur : `docker exec -it <container-name>`
* Arrête et supprime les conteneurs, les réseaux et les volumes associés à une configuration spécifiée dans un fichier docker-compose.yml :```docker-compose down``` <br>
* Supprimer les images inutilisées : ```docker image prune -a```<br>
* Supprime les volumes Docker inutilisés : ```docker volume prune``` <br>
* Effacer la cache du VPS : `apt clean` <br>



