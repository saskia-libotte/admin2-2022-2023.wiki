## Organisation des fichiers de configuration
Les fichiers de configuration de l'Intranet sont trouvables dans [DB](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_interne/DB).
On peut y retrouver :
* un `Dockerfile`
* un fichier `db.sql` qui permet de créer la base de données qui sera utilisée pour les sites web.

## Modification du service
Les modifications sur le service comme par exemple changer le mot de passe se font dans le `Dockerfile`<br>
Pour les modifications de la base de données comme par exemple la modification, la création ou la suppression de table ou de l'utilisateur il faut modifier les parties `CREATE USER` ou `CREATE TABLE` et `INSERT INTO`

## Mise à jour
Afin de mettre à jour le service il faut utiliser ces deux commandes. Ne pas oublier de redémarrer le service.
```
apt-get update
apt-get upgrade mysql-server
```
## Erreurs fréquentes
L'erreur la plus fréquente vient de la syntaxe des fichiers. Vérifier bien les similitudes entre les données côté db et les données dans les fichiers du serveur web.
## Troubleshooting
un bon moyen de troubleshooter le service est d’aller voir les fiches de logs : `/var/log/mysql.log`
>`tail <filename>` vous permettra d'avoir uniquement les dernières lignes du fichier, ce qui facilitera le debug via les logs.<br>
