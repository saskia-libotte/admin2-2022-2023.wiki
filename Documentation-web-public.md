## Organisation des fichiers de configuration
Les fichiers de configuration du __web public__ sont trouvables dans [web](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_externe/web).<br>
On peut y retrouver:
* un `Dockerfile`
* un fichier `apache2.conf` 
* un fichier `b2b.conf` 
* un dossier `html` contenant la page du site statique
* un dossier `php` contenant la page du site dynamique

> Il est important de savoir que pour notre serveur web public nous utilisons la configuration VirtualHost d'apache2. Celle-ci permet d'héberger plusieurs sites sur le même serveur en utilisant une seule instance d’apache et chaque site est isolé des autres. Chaque VirtualHost possède donc sa propre configuration.

## Modification du service
La modification d’un site déjà existant se fait dans les fichiers `index.php` ou `index.html` décrits ci dessus. <br>
Pour l'ajout d'un site il faut d’abord avoir le fichier `index.php` ou `index.html` contenant la nouvelle page.<br> 
Après cela, il ne faut pas oublier de créer un VirtualHost pour la page dans le fichier `apache2.conf`. <br> 
Ensuite ne pas oublier d’ajouter le nouveau site à certbot à fin de passer le site en https:<br>
```
/usr/bin/certbot certbot --apache
```
Et pour finir, ajouter l’adresse IP du serveur sur lequel se trouve le nouveau site dans le fichier de zone du soa externe.

## Mise à jour
Comme pour le __DNS__ ou le __SOA__ il faut entrer les  commandes afin de mettre à jour apache2:
```
apt-get update 
apt-get install --only-upgrade apache2
service apache2 restart
```

## Erreurs fréquentes
- syntaxe des fichiers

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
