## Organisation des fichiers de configuration

## Modification du service

## Mise à jour
* postfix
```
sudo apt update
sudo apt-get install -y postfix postfix-mysql
```
* dovecot
```
sudo apt-get install -y dovecot-core dovecot-imapd dovecot-mysql
sudo apt-get install -y dovecot-sieve dovecot-managesieved
```
## Erreurs fréquentes
syntaxe <br>
attention à la config firewall et les ports 25,110, 143 993,  220, 465 <br>
## Troubleshooting
les logs `var/log` <br>
commandes <br>
* `service postfix status`
* `dig smtp.<domainname>` si le domaine existe
* `netstat -ant | grep 25`connexions smtp sont établies sur le port 25
* `service dovecot status`
