## tentatives

Après avoir passé de nombreuses heures sur le mail, et n'y arrivant toujours pas, nous avons demandé a chatGPT les différentes erreurs que nous aurions pu avoir. Aucune aide de sa part ne nous a servi hormis quelque problème de syntaxe. Par la suite nous avons discuté avec d'autres groupes afin de savoir si eux y arrivaient. Ils nous ont donnés des piste qui ne nous ont pas fait avancé non plus. Suite a cela, nous avons décidé de changer d’hébergeur, passant de DigitalOcean à OVH. Ainsi la configuration du pare-feu était plus simple mais surtout le port 25 n'était pas bloqué par défaut sur les nouveaux VPS demandés. Après notre changement d’hébergeur, nous avons essayé mais, le mail ne fonctionnait toujours pas dans aucun sens. Après avoir épluché en détails nos configurations, nous avons essayé de mettre les mêmes commandes pour la création de user dans le dockerfile du conteneur mail et dans le container d'un user public. Suie a cette modification, nous avons réessayé et nous avons constaté que le mail fonctionnais dans un sens. Après avoir essayé de nombreuses choses après cela, comme des changement de configuration au niveau de postfix et dovecot. Le mail ne fonctionnais toujours pas de l'extérieur vers l’intérieur.

## Le serveur SMTP n’est pas Open Relay : 
Ces étapes aident à limiter votre serveur SMTP en n'autorisant que les adresses IP de confiance à envoyer des e-mails. Cela évite qu'il soit utilisé comme un Open Relay, qui pourrait permettre à des tiers non autorisés d'envoyer des e-mails via votre serveur.

Ouvrir le fichier de configuration principal de Postfix (main.cf : )`sudo nano /etc/postfix/main.cf`

Y ajouter ceci : 
```
smtpd_recipient_restrictions = permit_mynetworks, reject_unauth_destination
smtpd_relay_restrictions = permit_mynetworks, reject_unauth_destination
```
Vérifier que la directive mynetworks est correctement configurée. Cette directive spécifie les réseaux ou les adresses IP qui sont autorisés à envoyer des e-mails via le serveur SMTP
```
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
```
* Sauvegarder les modifications
* Redémarrer le service Postfix pour appliquer les modifications : `sudo service postfix restart`

## Les communications mail sont chiffrées (SMTP et POP/IMAP ) :

Avoir un certificat SSL/TLS valide pour notre domaine.
Ouvrir le fichier de configuration principal de Postfix (main.cf : )`sudo nano /etc/postfix/main.cf`
Pour activer le chiffrement SMTP (TLS) pour les connexions sortantes : 
```
smtp_tls_security_level = may
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
Pour activer le chiffrement POP/IMAP (TLS) pour les connexions entrantes : 
imap_ssl_cert_file = /etc/ssl/certs/ssl-cert-snakeoil.pem
imap_ssl_key_file = /etc/ssl/private/ssl-cert-snakeoil.key
pop3_ssl_cert_file = /etc/ssl/certs/ssl-cert-snakeoil.pem
pop3_ssl_key_file = /etc/ssl/private/ssl-cert-snakeoil.key
```
* Sauvegarder les modifications
* Redémarrer les services Postfix, Dovecot pour appliquer les modifications :
* `sudo service postfix restart`
* `sudo service dovecot restart`