## Organisation des fichiers de configuration
Les fichiers de configuration du __SOA public__ sont trouvables dans [ns](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_externe/ns).
On peut y retrouver :
* un `Dockerfile` 
* un fichier `mmes-2.ephec-ti.be` contenant les RR de la zone et les informations pour la délégation.
> n'étant pas propriétaire des adresses IP et ne les connaissant pas, nous n’avons donc pas de zone reverse  dans le fichier. 
* un fichier `named.conf` contenant les directives (casiment semblable au fichier `named.conf` du [soa interne](https://github.com/saskia-libotte/admin2-2022-2023/wiki/Documentation-SOA-DNS)


## Modification du service
Le modification du service se font dans le fichier `mmes-2.ephec-ti.be`. Pour l'ajout d'un site web, il faut d’abord que tout la configuration de celui-ci ait été faite au préalable. Pour ce faire voir la section [web externe](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_externe/web). Ensuite ajouter les nouveaux RR pour le service, ici pour un site web `toto`: 
```
toto        IN     A       209.38.227.83 
```
Pour la suppression d'un site web du soa, il faut supprimer ses RR dans le fichier `mmes-2.ephec-ti.be`. <br> 
Et pour avoir les dernières modifications, ne pas oublier de redémarrer le service. 
## Mise à jour
## Erreurs fréquentes
* Faire bien attention aux erreurs de syntaxe
* Faire attention aussi lors de l'utilisation d'un firewall, car ce dernier bloque automatiquement le port 53.
* Faire bien attention aux erreurs de configurations

## Troubleshooting
* vérifier syntaxe fichier config
```
named-checkconf <filename>
```
* vérifier fichiers de zones
```
named-checkzone <filename> <filename>
```
qui retournera OK, s'il n'y a aucune erreur.<br>
les commandes
*dig : requete dns à un resolver
* nmap : ports ouverts
* ping : disponibilité 
* MX toolbox