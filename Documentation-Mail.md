# Mail Interne

## Organisation des dichiers de configuration
Les fichiers de configuration de l'Intranet sont trouvables dans [mail](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_interne/mail).
<br> On peut y retrouver :
* un `Dockerfile` qui permet l'installation de des services de messagerie Dovecot et Postfix. Permet aussi la creation des utilisateurs via la commande `adduser`
* un fichier `dovecot.conf`qui permet l’activation de `POP3` et `IMAP` et les configurations sur les utilisateurs et du stockage. 
* un fichier ` main.cf` qui contient les informations nécessaire à “l’identité” du  serveur et `postfix`.

## Modification du service
La modification du service consiste à ajouter ou  supprimer un utilisateur ou encore modifier les informations d’un utilisateur existant. <br>
Pour se faire il suffit : 
*  d’ajouter, de supprimer ou de modifier les données de l’utilisateur du fichier `.muttrc` dans le `Dockerfile` du serveur mail. 
* ne pas oublier de redémarrer le service après les modifications.

## Mise à jour

## Erreurs fréquentes
Les erreurs fréquentes proviennent soit 
* de l’envoie de mail 
> vérifier que la configuration du fichier `.muttrc` chez l'utilisateur est correcte et que les données (mot de passe et nom utilisateur) sont bien identiques coté serveur. 
* de la connexion aux boites mails
> toujours analyser les log dans ce cas et vérifier que la syntaxe et les données comme l’IP par exemple sont correctes.
## Troubleshooting
Mise à part les deux points précédent un bon moyen de troubleshooter le service est d’aller voir les fiches de logs :  `/var/log/postfix.log` ou `/var/log/dovecot.log`
>`tail <filename>` vous permettra d'avoir uniquement les dernières lignes du fichier, ce qui facilitera le debug via les logs.<br>

