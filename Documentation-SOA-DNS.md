## Organisation des fichiers de configuration
Les fichiers de configuration du __SOA public__ sont trouvables dans [ns](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_externe/ns).<br>
On peut y retrouver :
* un `Dockerfile` 
* un fichier `mmes-2.ephec-ti.be` contenant les RR de la zone et les informations pour la délégation.
> n'étant pas propriétaire des adresses IP et ne les connaissant pas, nous n’avons donc pas de zone reverse  dans le fichier. 
* un fichier `named.conf` contenant les directives (casiment semblable au fichier `named.conf` du [soa interne](https://github.com/saskia-libotte/admin2-2022-2023/wiki/Documentation-SOA-DNS)


## Modification du service
Les modifications du service se font dans le fichier `mmes-2.ephec-ti.be`. Pour l'ajout d'un site web, il faut d’abord que tout la configuration de celui-ci ait été faite au préalable. Pour ce faire, voir la section [web externe](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_externe/web). Ensuite ajouter les nouveaux RR pour le service, ici pour un site web `toto`: 
```
toto        IN     A       209.38.227.83 
```
Pour la suppression d'un site web du soa, il faut supprimer les RR dans le fichier `mmes-2.ephec-ti.be`. <br> 
Et pour avoir les dernières modifications, ne pas oublier de redémarrer le service. 

## Mise à jour
Pour une mise à jour du service aller dans le conteneur du service et faites les commandes suivantes: 
```
apt-get install bind9 bind9-doc dnsutils$
service bind9 restart
```

## Erreurs fréquentes
* Faire bien attention aux erreurs de syntaxe
* Faire attention aussi lors de l'utilisation d'un firewall, car ce dernier bloque automatiquement le port 53.
* Faire bien attention aux erreurs de configurations
## Troubleshooting
* Un bon réflexe à avoir est d’aller consulter les logs du serveur 
>`tail error.log` vous permettra d'avoir uniquement les dernières lignes du fichier, ce qui facilitera le debug via les logs.<br>
* Pour vérifier la syntaxe du fichier de configuration utiliser la commande  suivante dans le conteneur: 
```
named-checkconf <filename>
```
* Pour vérifier la bonne configuration des fichiers de zones utiliser la commande  suivante dans le conteneur: 
utiliser la commande  suivante dans le conteneur: 
```
named-checkzone <filename> <filename>
```
qui retournera OK, s'il n'y a aucune erreur.<br>
<br>
En plus de ces dernières il existe d’autre commande intéressante comme par exemple: 
* `dig `: qui permet de faire une requête DNS à un resolver.
* `nmap `: qui permet de visualiser les ports ouverts.
* `ping `: qui permet de voir la disponibilité d’un hôte.
<br>
Et pour finir le site [MX Toolbox](https://mxtoolbox.com/) qui permet de vérifier le bon fonctionnement du DNS.