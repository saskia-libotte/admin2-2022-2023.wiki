
## Organisation des fichiers de configuration
Les fichiers de configuration du __mail interne__ sont trouvables dans [mail](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_interne/mail).
<br> On peut y retrouver :
* un `Dockerfile` qui permet l'installation des services de messagerie Dovecot et Postfix. Permet aussi la création des utilisateurs via la commande `adduser`
* un fichier `dovecot.conf`qui permet l’activation de `POP3` et `IMAP` ainis que les configurations sur les utilisateurs et leur stockage. 
* un fichier `main.cf` qui contient les informations nécessaire à “l’identité” du  serveur et `postfix`.

## Modification du service
La modification du service consiste à ajouter ou  supprimer un utilisateur ou encore modifier les informations d’un utilisateur existant. <br>
Pour se faire il suffit : 
*  d’ajouter, de supprimer ou de modifier les données de l’utilisateur du fichier `.muttrc` dans le `Dockerfile` du serveur mail. On ajoutant son compte avec une ligne 
```
RUN adduser <username> && echo "<username>:<password>" | chpasswd
```
* ne pas oublier de redémarrer le service après les modifications afin qu'elles soient effectives.

## Mise à jour
Afin de mettre à jour le service il faut utiliser les commandes suivantes. Et ne pas oublier de redémarrer le service.

```
apt-get updat
apt-get install --only-upgrade porstfix
apt-get install --only-upgrade dovecot
```
## Erreurs fréquentes

* Problème d'envoi de mail 
* Problème de connexion aux boites mails
## Troubleshooting
* Aller voir les fiches de logs :  `/var/log/postfix.log` ou `/var/log/dovecot.log`
>`tail <filename>` vous permettra d'avoir uniquement les dernières lignes du fichier, ce qui facilitera le debug via les logs.<br>
* Vérifier que la configuration du fichier `.muttrc` de l'utilisateur est correcte et que les données (mot de passe et nom utilisateur) sont bien identiques coté serveur. 



