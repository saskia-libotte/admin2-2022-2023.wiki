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
Le premier réflexe en cas de sooucis est d'aller voir les logs `var/log` <br>
On peut aussi utiliser les commandes <br>
* `service postfix status` : pour voir l'état du service
* `dig smtp.<domainname>` : permet de savoir si le domaine existe bien
* `netstat -ant | grep 25`: vérifier que les connexions smtp sont bien établies sur le port 25
* `service dovecot status` : pour voir l'état du service

## Analyse complémentaires

Après avoir passé de nombreuses heures sur le mail, et n'y arrivant toujours pas, nous avons demandé a chatGPT les différentes erreurs que nous aurions pu avoir. Aucune aide de sa part ne nous a servi hormis quelque problème de syntaxe. Par la suite nous avons discuté avec d'autres groupes afin de savoir si eux y arrivaient. Ils nous ont donnés des piste qui ne nous ont pas fait avancé non plus. Suite a cela, nous avons décidé de changer d’hébergeur, passant de DigitalOcean à OVH. Ainsi la configuration du pare-feu était plus simple mais surtout le port 25 n'était pas bloqué par défaut sur les nouveaux VPS demandés. Après notre changement d’hébergeur, nous avons essayé mais, le mail ne fonctionnait toujours pas dans aucun sens. Après avoir épluché en détails nos configurations, nous avons essayé de mettre les mêmes commandes ppour la création de user dans le dockerfile du conteneur mail et dans le container d'un user public. Suie a cette modification, nous avons réessayé et nous avons contaté que le mail finctionnais dans un sens. 
