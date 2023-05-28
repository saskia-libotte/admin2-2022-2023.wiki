# ERP
## Organisation des dichiers de configuration
Les fichiers de configuration de l'__Intranet__ sont trouvables dans [WEB](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_interne/web).<br> 
On peut y retrouver : 
* un `Dockerfile` 
* un fichier `apache2.conf`qui contient les directives du serveur web.
* un fichier `ìndex.php` qui est la page web de notre intranet.
## Modification du service 
__to be done__
## Mise à jour
Comme pour le __DNS__ ou le __SOA__ il faut entrer 3 commandes pour mettre a jour apache2:
```
sudo apt-get update 
sudo apt-get install --only-upgrade apache2
sudo service apache2 restart
```
On va tout d’abord chercher les packages susceptibles d’être mis à jour. Ensuite on va mettre à jour uniquement apache2. Et pour avoir la mise à jour il faut redémarrer le service.

## Erreurs fréquentes
Les erreurs peuvent venir de: 
* une erreur syntaxe dans les fichiers de configuration . La commande suivante permet de vérifer cela: 
```
apache2# apachectl configtest
```
* l'utilisation d'un version trop ancienne d'apache entrainera des bugs
## Troubleshooting
Le premier réflexe doit être d’aller regarder dans le fichier de log error.log du serveur dans le `var/log`.
<br>
> `tail error.log` vous permtra d'avoir uniquement les derniers lignes du ficher, ce qui facile le debug via les logs.
Ensuite utiliser la commande suivante afin de tester les différentes: 
* La commande links: permet de lancer la page web depuis la ligne de commande
> ne pas oulblier de mettre `http://` sinon on aura une erreur.
