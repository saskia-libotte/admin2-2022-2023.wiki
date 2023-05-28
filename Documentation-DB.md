## Organisation des fichiers de configuration
Les fichiers de configuration de l'Intranet sont trouvables dans [db](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_interne/DB).
On peut y retrouver :
* un `Dockerfile`
* un fichier `db.sql` qui permet de créer la base de données pour les sites web avec une seule table.

## Modification du service
Les modifications sur le service comme par exmple changer le mot de pas se font dans le `Dockerfile`<br>
Pour les modifications sur la base de données comme par exemple la modification, la creation ou la supression de table ou de l'utilisateur il faut modifier les parties `CREATE USER` ou `CREATE TABLE` et `INSERT INTO`

## Mise à jour

## Erreurs fréquentes
L'erreur la plus fréquente vient de la syntaxe des fichiers. Vérifier bien les similitudes entre les données côté db et les données dans les fichiers du serveur web. re 
## Troubleshooting
un bon moyen de troubleshooter le service est d’aller voir les fiches de logs : `/var/log/mysql.log`
>`tail <filename>` vous permettra d'avoir uniquement les dernières lignes du fichier, ce qui facilitera le debug via les logs.<br>
