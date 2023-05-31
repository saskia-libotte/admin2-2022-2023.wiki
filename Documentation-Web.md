## Organisation des fichiers de configuration
Les fichiers de configuration de l'__Intranet__ sont trouvables dans [web](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_interne/web).<br> 
On peut y retrouver : 
* un `Dockerfile` 
* un fichier `apache2.conf`qui contient les directives du serveur web.
* un fichier `ìndex.php` qui est la page web de notre intranet.

## Modification du service 
si on souhaite modifié la page web, il suffit de modifier le fichier `index.php` qui correspond à la page web. Si on souhaite modifier la configuration de Apache2, on modifie alors le fichier `apache2.conf`

## Mise à jour
Comme pour le __DNS__ ou le __SOA__ il faut entrer les commandes suivantes pour mettre à jour apache2:
```
sudo apt-get update 
sudo apt-get install --only-upgrade apache2
sudo service apache2 restart
```
On va tout d’abord chercher les packages susceptibles d’être mis à jour. Ensuite on va mettre à jour uniquement apache2. Et pour avoir la mise à jour il faut redémarrer le service.

## Erreurs fréquentes
* Faire bien attention aux erreurs de syntaxe
* Utiliser une version trop ancienne d'apache entraînera des bugs

## Troubleshooting
* Un bon réflexe est d’aller regarder dans le fichier des logs `error.log` du serveur dans le `var/log`.
>`tail error.log` vous permettra d'avoir uniquement les dernières lignes du fichier, ce qui facilitera le debug via les logs.<br>
* Pour vérifier la syntaxe du fichier de configuration : 
```
apachectl configtest
```
* links: permet de lancer la page web depuis la ligne de commande
> ne pas oublier de mettre `http://` sinon on obtient une erreur.
