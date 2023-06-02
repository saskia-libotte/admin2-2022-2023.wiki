## Tentatives

Après avoir passé de nombreuses heures ainsi que de nombreux commits concernant le mail, et n'y arrivant toujours pas, nous avons demandé à chatGPT les différentes erreurs que nous aurions pu avoir.

Aucune aide de sa part ne nous a servi hormis quelques problèmes de syntaxe. 

Par la suite, nous avons discuté avec d'autres groupes afin de savoir si eux y arrivaient. Ils nous ont donnés des piste qui ne nous ont pas fait avancé non plus. 

Suite à cela, nous avons décidé de changer d’hébergeur, passant de DigitalOcean à OVH. Ainsi la configuration du pare-feu était plus simple mais surtout le port 25 n'était pas bloqué par défaut sur les nouveaux VPS demandés. 

Après notre changement d’hébergeur, nous avons essayé mais, le mail ne fonctionnait toujours pas dans aucun sens. Après avoir épluché en détails nos configurations, nous avons essayé de mettre les mêmes commandes pour la création de user dans le dockerfile du conteneur mail et dans le container d'un user public. 

Suite à cette modification, nous avons réessayé et nous avons constaté que le mail fonctionnait dans un sens. Après avoir essayé de nombreuses choses après cela, comme des changements de configuration au niveau de postfix et dovecot. Le mail ne fonctionnait toujours pas de l'extérieur vers l’intérieur.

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
```
Pour activer le chiffrement POP/IMAP (TLS) pour les connexions entrantes : 
```
imap_ssl_cert_file = /etc/ssl/certs/ssl-cert-snakeoil.pem
imap_ssl_key_file = /etc/ssl/private/ssl-cert-snakeoil.key
pop3_ssl_cert_file = /etc/ssl/certs/ssl-cert-snakeoil.pem
pop3_ssl_key_file = /etc/ssl/private/ssl-cert-snakeoil.key
```
* Sauvegarder les modifications
* Redémarrer les services Postfix, Dovecot pour appliquer les modifications :
* `sudo service postfix restart`
* `sudo service dovecot restart`

## SpamAssassin : 

Afin de mettre en place un anti-spam au niveau du MX d’un serveur mail Postfix avec Dovecot nous avons prévu d’utiliser SpamAssassin dont les étapes d'installation et de configuration sont les suivantes :

Commencer d’abord par installer SpamAssassin
`
apt-get install spamassassin
`

Configurer Postfix en allant dans le fichier main.cf
```
header_checks = regexp:/etc/postfix/header_checks
body_checks = regexp:/etc/postfix/body_checks
mime_header_checks = regexp:/etc/postfix/mime_header_checks
```

Le préfixe `regexp`  est là pour signaler que le fichier contiendra des expressions régulières qui définit les règles de filtrages. 

Configurer les règles de filtrage dans les fichiers `header_checks`, `body_checks` et `mime_header_checks`. On peut y ajouter la regex suivante
```/^Subject:.*SPAM/ REJECT ce message est défini comme un  spam.```

Activer ensuite les règles de filtrages.
```
postmap /etc/postfix/header_checks
postmap /etc/postfix/body_checks
postmap /etc/postfix/mime_header_checks
```

Redémarrer le service afin d’avoir les modifications.
`service postfix restart`

## Déployer SPF : 

Dans la console de gestion DNS de notre nom de domaine : `v=spf1 include:mmes-2.ephec-ti.be -all`

## Déployer DKIM : 

Générez une paire de clés DKIM sur notre serveur grâce à un outil où on peut générer des clés DKIM ( ex : OpenDkim )
* Installer OpenDkim : `sudo apt-get install opendkim opendkim-tools`
* Générer une paire de clés DKIM : `sudo opendkim-genkey -b 2048 -d mmes-2.ephec-ti.be -s mail`
Lors de la génération de clés, on obtient deux fichiers : `mail.private` et `mail.txt`. Le fichier `mail.private` contient la clé privée qui doit être conservée en sécurité sur notre serveur. Le fichier mail.txt contient la clé publique DKIM.
* On copie la clé publique (contenu du fichier mail.txt) dans le gestionnaire DNS de notre domaine. 
* Créer un nouvel enregistrement TXT pour `_domainkey.mmes-2.ephec-ti.be` et on colle la clé publique en tant que valeur.
Dans le fichier de configuration d'OpenDKIM (`/etc/opendkim.conf`), mettre ces commandes :
```
KeyTable       refile:/etc/opendkim/key.table
SigningTable   refile:/etc/opendkim/signing.table 
```

Créer les fichiers `key.table` et `signing.table` dans le répertoire `/etc/opendkim`/ avec ces configurations:
```
sudo touch /etc/opendkim/key.table
sudo touch /etc/opendkim/signing.table
sudo nano /etc/opendkim/key.table
sudo nano /etc/opendkim/signing.table
```
Dans `key.table`, ajouter la ligne suivante : ```mail._domainkey.mmes-2.ephec-ti.be mmes-2.ephec-ti.be:mail:/etc/opendkim/mail.private```
Dans `signing.table`, ajouter la ligne suivante : ```*@mmes-2.ephec-ti.be mail._domainkey. mmes-2.ephec-ti.be```
* Modifier les permissions des fichiers de clés privées pour garantir leur sécurité :
```
sudo chown opendkim:opendkim /etc/opendkim/mail.private
sudo chmod 400 /etc/opendkim/mail.private
```
* Ensuite redémarrer le service OpenDKIM pour appliquer les modifications :
`sudo service opendkim restart`

## Déployer DMARK :

Dans la console de gestion DNS de notre nom de domaine.
* Créer un enregistrement DNS de type TXT pour notre domaine. Le nom de l'enregistrement sera "_dmarc.mmes-2.ephec-ti.be"
* Dans la valeur de l'enregistrement TXT, on configure la politique DMARC : `v=DMARC1; p=quarantine; rua=mailto:pauline@mmes-2.ephec-ti.be; ruf=mailto:pauline@ mmes-2.ephec-ti.be; fo=1`
* Sauvergarder les modifications dans la console de gestion DNS.

Une fois que DMARC est déployé, les serveurs de messagerie recevant des e-mails de notre domaine pourront vérifier si les e-mails sont conformes à la politique DMARC spécifiée. En fonction de la politique DMARC, les actions telles que la mise en quarantaine, le rejet ou la surveillance des e-mails non conformes peuvent être appliquées.

## Sources
*  Contributors to Wikimedia projects. (2006, December 7). DMARC - Wikipedia. Wikipedia, the free encyclopedia. https://en.wikipedia.org/wiki/DMARC
*  How to use DKIM for email in your custom domain. (n.d.). Microsoft Learn: Build skills that open doors in your career. https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/email-authentication-dkim-configure?view=o365-worldwide 
*  Set up SPF to help prevent spoofing. (n.d.). Microsoft Learn: Build skills that open doors in your career. https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/email-authentication-spf-configure?view=o365-worldwide 
*  Contributeurs aux projets Wikimedia. (2020, March 5). Open relay — Wikipédia. Wikipédia, l'encyclopédie libre. https://fr.wikipedia.org/wiki/Open_relay 
*  Comment chiffrer ses e-mails (Gmail, Outlook, iOS, OSX, Android). (n.d.). Comparitech. https://www.comparitech.com/fr/blog/vpn-confidentialite/comment-chiffrer-ses-e-mails/ 
