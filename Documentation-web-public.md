## Organisation des fichiers de configuration
Les fichiers de configuration du __web public__ sont trouvables dans [web](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_externe/web).<br> 
> Il est important de savoir que pour notre serveur web public nous utilisons la configuration VirtualHost d'apache2. Celle-ci permet d'héberger plusieurs sites sur le même serveur en utilisant une seule instance d’apache et chaque site est isolé des autres. Chaque VirtualHost possède donc sa propre configuration.
On peut y retrouver:
* un `Dockerfile`
* un fichier 
## Modification du service
ajouter
- créer un fichier .html
- créer un VirtualHost
- créer un ssl.conf pour l https
- ajouter l'ip au soa externe
 
## Mise à jour
mise a jour comande : <br>
````
sudo apt-get update && sudo apt-get upgrade
sudo apt install apache2
````
## Erreurs fréquentes
- syntaxe des fichiers
```
apache2# apachectl configtest
```
- en cas d'utilisations de firewall attention au port 80 et 443
- mauvais certificat pour le HTTPS
## Troubleshooting
permier reflexe les logs <br>
* `error.log` et `acces.log` dans `var/log/apache2`<br>
les commandes de tests<br>
* dig: requetes dns 
* links: lancer la page dans le terminale
* curl: verifier connectivité aux URLs
* [MX ToolBox](https://mxtoolbox.com/) : vérifier bon fonctionnement https
