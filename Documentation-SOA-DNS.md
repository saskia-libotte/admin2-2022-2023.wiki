## Organisation des fichiers de configuration

Les fichiers de configuration du __SOA__ sont trouvables dans [SOA](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_interne/soa).<br>
On peut y retrouver :

* un `Dockerfile` dans lequel nous avons choisi d'utiliser une image ubuntu/bind9 maintenue par [Canonical](https://hub.docker.com/u/ubuntu).

>Elle reçoit les mises à jour de sécurité et offre la dernière combinaison de Bind9 et Ubuntu. Dont la dernière le 25 mai 2023 (à date du 25 mai 2023).

* un fichier `named.conf` dans lequel on renseigne d'abord les options globales du serveur ( répertoire de cache, autorisation de requête, autorisation de récursion et adresses IP à écouter). Ensuite, on renseigne les différentes zones pour le serveur DNS (zone "." permet la résolution DNS, zone "localhost" permet la résolution des noms locaux, zone "127.in-addr.arpa" permet la résolution des IP en noms de domaines, zone "woodytoys.lab" et zone "0.168.192.in-addr.arpa" permet la résolution des IP internes en noms de domaines.) 
* un fichier `woodytoys.lab` qui contient les RR de la zone.
* un fichier `reverse.lab` qui contient les PTR de la zone.
* un fichier `woodytoys_public` qui permet de joindre l'exterieur depuis l'interieur .

Les fichiers de configuration du Resolver sont trouvables dans [Resolver](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_interne/resolver).<br>
On peut y retrouver :

* un `Dockerfile` dans lequel nous avons choisi d'utiliser une image ubuntu/bind9 maintenue par [Canonical](https://hub.docker.com/u/ubuntu).

> Elle reçoit les mises à jour de sécurité et offre la dernière combinaison de Bind9 et Ubuntu. Dont la derniere le 25 mai 2023 (à date du 25 mai 2023).

* un fichier `named.conf` dans lequel on renseigne d'abord les options globales du serveur (dossier de travail, le fichier PID, les IP écoutées et les IP autorisées à faire des requêtes). Ensuite, on renseigne les différentes zones que gère le serveur (zone "." qui est la zone racine, zone "localhost" qui donne l'information sur les IP locales et zone "woodytoys.lab" qui est la zone locale avec un serveur DNS de redirection spécifié). Et enfin, on y renseigne les fichiers de données DNS pour chaque zone.

## Modification du service

Si l'on veut ajouter un nouveau sous-réseau, il faut ajouter dans le SOA l'adresse de ce dernier dans le allow-querry du `named.conf`. Et pour le Resolver, il faut ajouter l'adresse du sous-réseau dans le `allow-recusion` du `named.conf`

## Mise à jour
Voici les commandes à utiliser afin de faire une mise à jour de bind9:
```
sudo apt-get update 
sudo apt-get install --only-upgrade bind9
sudo service bind9 restart
```

On va tout d’abord chercher les packages susceptibles d’être mis à jour. Ensuite on va mettre à jour uniquement bind9. Et pour avoir la mise à jour il faut redémarrer le service.
## Erreurs fréquentes
* Faire attention à la configuration du fichier de zone.
* Faire attention lors de l'utilisation d'un firewall, car ce dernier bloque automatiquement le port 53.

## Troubleshooting
Le premier reflexe en cas de dysfonctionnement du DNS est de consulter les logs dans `var/log` <br>
Pour vérifier la syntaxe des fichiers on peut utiliser la commande:
```
named-checkzone <filename> <filename>
```
qui retournera OK, s'il n'y a aucune erreur.<br>
Ensuite un autre bon reflex à avoir c'est d'utiliser les commandes suivantes:
* `dig` : permet de faire des requêtes DNS à un résolveur DNS
* `nmap` : permet de vérifier les ports ouverts
* `ping` : permet de vérifier la disponibilité d'un hôte