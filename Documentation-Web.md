# ERP
## Organisation des dichiers de configuration
Les fichiers de configuration de l'__Intranet__ sont trouvables dans [WEB](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_interne/web).<br> 
On peut y retrouver : 
* un `Dockerfile` 
* un fichier `apache2.conf`qui contient les directives du serveur web.
* un fichier `ìndex.php` qui est la page web de notre intranet.
## Modifier le service 
Afin d'ajouter une nouveau site web il va falloir: 
* Créer les fichiers `.php`
Afin de modifier un site il suffit de modifier le fichier 
## Mise à jour
Comme pour le __DNS__ ou le __SOA__ il faut entrer 3 commandes pour mettre a jour apache2:
```
sudo apt-get update 
sudo apt-get install --only-upgrade apache2
sudo service apache2 restart
```
## Erreurs fréquentes
- mauvaise config 
- utilisation d'une ancienne version d'Apache
## Troubleshooting
Les logs
* La commande elinks: Permet de lancer la page web depuis la ligne de commande
* curl: Permet de vérifier la connectivité aux URLs