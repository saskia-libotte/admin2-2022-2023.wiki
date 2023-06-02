## Organisation des fichiers de configuration

## Modification du service

## Mise à jour
```
apt-get update
apt-get install --only-upgrade porstfix
apt-get install --only-upgrade dovecot
```
## Erreurs fréquentes
* Faire attention à la syntaxe des fichiers de configuration
* Faire attention à la configuration du firewall et les ports 25,110, 143 993,  220, 465 
## Troubleshooting
les logs `var/log` <br>
commandes <br>
* `service postfix status`
* `dig smtp.<domainname>` si le domaine existe
* `netstat -ant | grep 25`connexions smtp sont établies sur le port 25
* `service dovecot status`
