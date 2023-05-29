## Organisation des fichiers de configuration
Les fichiers de configuration du __SOA public__ sont trouvables dans [ns](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_externe/ns).
On peut y retrouver :
* un `Dockerfile` 
* un fichier `mmes-2.ephec-ti.be` contenant les RR de la zone et les informations pour la délégation.
> n'étant pas propriétaire des adresses IP et ne les connaissant pas, nous n’avons donc pas de zone reverse  dans le fichier. 
* un fichier `named.conf` contenant les directives (casiment semblable au fichier `named.conf` du [soa interne](https://github.com/saskia-libotte/admin2-2022-2023/wiki/Documentation-SOA-DNS)
* (((( quid de revers.lab )))) 

## Modification du service
Le modification du service se font dans le fichier `mmes-2.ephec-ti.be`. Pour l'ajout d'un site web, il faut d’abord que tout la configuration de celui-ci ait été faite au préalable. Pour ce faire voir la section [web externe](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_externe/web). Ensuite ajouter les nouveaux RR pour le service, ici pour un site web `toto`: 
```
toto        IN     A       209.38.227.83 
```
## Mise à jour
## Erreurs fréquentes
## Troubleshooting
