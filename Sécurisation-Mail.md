# Identification des risques

### SPAM 
Le SPAM est une pratique consistant à envoyer de manière répétée un message électronique, souvent à caractère publicitaire, à un grand nombre d'internautes sans leur consentement préalable. Cette pratique est souvent considérée comme intrusive et peut être source d'irritation pour les destinataires des messages.

### Phishing 
Le phishing est une technique d'arnaque en ligne utilisée pour obtenir des informations personnelles et confidentielles telles que les identifiants de connexion, les informations bancaires, ou les données de carte de crédit, en se faisant passer pour une entité de confiance via des e-mails, des messages ou des sites Web frauduleux.

### Spoofing 
Le spoofing est une technique de falsification d'informations en ligne qui implique la modification ou la création de données trompeuses pour induire en erreur les destinataires en leur faisant croire que ces informations sont légitimes et fiables.

### DDOS 
Le DDoS (Distributed Denial of Service) est une attaque informatique qui vise à rendre un site Web ou un service en ligne indisponible en surchargeant le serveur cible avec un grand nombre de demandes de connexion provenant de plusieurs sources d'attaque distribuées à travers Internet. Cette technique d'attaque peut entraîner une interruption de service pour les utilisateurs.

### Man-in-the-Middle 
L'attaque Man-in-the-Middle (MITM) est une technique de cyberattaque où un attaquant intercepte les communications entre deux parties, sans que celles-ci ne s'en aperçoivent, afin d'espionner ou de modifier les échanges de données. Cette attaque peut être utilisée pour voler des informations sensibles telles que des mots de passe, des informations bancaires, ou des données de carte de crédit, ou pour tromper les victimes en leur faisant croire qu'elles communiquent avec une source de confiance.

# Contre mesure

### SPAM 
Utiliser le logiciel SpamAssassin qui supprime le spam. On peut aussi utiliser des filtres anti-spam robustes qui analysent les e-mails entrants et identifient les messages suspects en se basant sur des critères tels que l'expéditeur, le contenu du message et les liens inclus.

### DDOS 
Utiliser des mesures de sécurité telles que des pares-feux et des services de protection DDoS pour prévenir ce type d'attaque. Il est possible d'instaurer un système de surveillance de charge pour détecter toute activité de trafic anormale.

### MITM 
Utiliser le cryptage de bout en bout pour garantir que les communications sont sécurisées entre l'utilisateur et le serveur de messagerie.

### Spoofing 
Utiliser des filtres anti-spoofing pour identifier et bloquer les courriels frauduleux. Il est possible aussi de utiliser les filtres sur l'expéditeur en mettant dans une blacklist ou une whitlist de certains fournisseurs d'emails.

# Tableau récapitulatif

|Menace  | Probabilité |Impact|Contre-mesure|
| ------------- | ------------- |------------- |------------- |
| SPAM | +++ |--  |Utiliser le logiciel SpamAssassin  |
| DDOS  | ++ | ++  |  système de surveillance de charge,  pares-feux |
| MIIT| +  |+++  |Utiliser le cryptage de bout en bout |
| SPOOFING| +++ |-- |  Filtres anti-spoofing|

# Choix 

### SpamAssassin 
* Installer et configurer SpamAssasin 
* Taper cette commande dans le terminal : `sudo apt-get install spamassassin`
* Pour utiliser SpamAssassin, vous devez configurer deux fichiers.
* La configuration suivante doit être ajoutée dans le fichier `/etc/spamassassin/local.cf `:<br>
`# SpamAssassin Configuration` <br>
`rewrite_header Subject  ****SPAM****`<br>
`use_bayes               1`<br>
`bayes_auto_learn        1`<br>
`required_score          5.0`<br>
`skip_rbl_checks         0`<br>
`report_safe             0 `<br>

* Pour activer SpamAssassin, vous devez modifier la variable ENABLED dans le fichier `/etc/default/spamassassin `. Changez la valeur de ENABLED de 0 à 1 pour activer SpamAssassin.
* Pour terminer, vous devez redémarrer SpamAssassin en utilisant la commande suivante: ` /etc/init.d/spamassassin restart`
 

### TLS
* Générez un certificat SSL/TLS en allant dans le dossier Postfix : 
* Cd/ etc/postfix
* Taper cette commande : openssl req -nodes -new -x509 -keyout dsfc.key -out dsfc.crt
* Éditez le fichier de configuration main.cf en ajoutant les lignes suivantes :<br>
`smtp_tls_security_level = may`<br>
`smtpd_tls_security_level = may` <br>
`smtp_tls_note_starttls_offer = yes `<br>
`smtpd_tls_received_header = yes `<br>
`smtpd_tls_loglevel = 1 `<br>
`smtpd_tls_key_file = /path/to/your/key.pem `<br>
`smtpd_tls_cert_file = /path/to/your/cert.pem`<br>
* Redémarrez votre serveur de messagerie pour appliquer les changements

### DMARK

* Accédez au DNS de votre domaine et ajoutez un enregistrement TXT contenant les informations suivantes : `_dmarc IN TXT « v=DMARC1 ; p = reject ; `

### SPF
* Accédez au DNS (Domain Name System) de votre domaine et ajoutez un enregistrement TXT contenant les informations suivantes` « nom de la zone » IN TXT « v :spf1 includ :mail.2TM-MES-2.ephec-ti.be ip4 :  « mettre l’ip » -all `

### OpenDKIM 
* Ouvrez un terminal et exécutez la commande suivante pour installer OpenDKIM
* `sudo apt-get install opendkim opendkim-tools`
* Ouvrez le fichier de configuration d'OpenDKIM (opendkim.conf) à l'aide d'un éditeur de texte, tel que Nano ou Vim : `sudo nano /etc/opendkim.conf`
* Modifiez la ligne "Mode v" en "Mode sv" pour indiquer que vous prévoyez également de signer les courriels sortants.
* Désactivez les commentaires pour les lignes suivantes : <br>
`Keyfile`<br>
`KeyTable`<br>
`SigningTable`<br>
`ExternalIgnoreList `<br>
`InternalHosts`<br>
* Pour terminer, insérez à la fin du fichier la ligne suivante : `Domain 2TM-MES-2.ephec-ti.be `et `RequireSafeKeys False`.
* Nous allons maintenant procéder à la configuration du fichier contenant la table de signatures en tapant la commande `nano /etc/opendkim/SigningTable`.
* Afin d'informer OpenDKIM qu'il doit signer les requêtes de votre domaine, vous devez ajouter la ligne suivante à la fin du fichier : `*@2TM-MES-2.ephec-ti.be default._domainkey. 2TM-MES-2.ephec-ti.be `.
* Sauvez le fichier
* Ouvrez le fichier qui continuer la table de clés en tapant la commande `nano /etc/opendkim/KeyTable`.
Insérez la ligne suivante dans le fichier pour indiquer l'emplacement de la clé privée DKIM : "default._domainkey. l2MES-4.ephec-ti.be l2MES-4.ephec-ti.be:default:/etc/opendkim/keys/ 2TM-MES-2.ephec-ti.be/default.private".
* Sauvez le fichier
* Ouvrez le fichier de configuration des hôtes de confiance de votre réseau en tapant la commande `nano /etc/opendkim/TrustedHosts`.
* Pour autoriser toutes les adresses e-mail de votre domaine, ajoutez la ligne `*.2TM-MES-2.ephec-ti.be ` à la fin du fichier.
* Nous allons à présent générer les clés privées et publiques. Dans un souci de flexibilité en cas de gestion de plusieurs domaines, vous devez créer un dossier pour votre domaine dans le dossier des clés en tapant la commande `mkdir /etc/opendkim/keys/ 2TM-MES-2.ephec-ti.be`.
* Nous allons créer les clés en utilisant l'outil `opendkim-genkey`. Pour ce faire, tapez la commande suivante : `opendkim-genkey -b 1024 -d 2TM-MES-2.ephec-ti.be -D /etc/opendkim/keys/ 2TM-MES-2.ephec-ti.be -s default -v`.
* Une fois les clés générées, il est nécessaire que OpenDKIM en soit le propriétaire pour pouvoir les utiliser. Vous pouvez changer le propriétaire en tapant la commande suivante : `chown opendkim:opendkim /etc/opendkim/keys -R`.
* La dernière étape consiste à connecter Postfix à OpenDKIM. Pour ce faire, ouvrez le fichier de configuration de Postfix en tapant la commande suivante : `nano /etc/postfix/main.cf`.
* Ajoutez les lignes suivantes à la fin du fichier de configuration de Postfix pour que celui-ci fasse appel à OpenDKIM lorsque nécessaire :<br>
 `smtpd_milters = inet:127.0.0.1:8891`<br>
`non_smtpd_milters = $smtpd_milters`<br>
`milter_default_action = accept`<br>
* Enfin, pour appliquer les changements, redémarrez le service OpenDKIM en tapant la commande suivante : `service opendkim restart`.
* Redémarrez également le service Postfix en tapant la commande suivante : `service postfix restart`.
* C'est terminé ! Vous avez maintenant correctement configuré OpenDKIM pour signer les emails sortants de votre domaine.

# Bibliographie


Utiliser DMARC pour valider les e-mails et les Ã©tapes de configuration - Office 365. (n.d.). Microsoft Learn: Build skills that open doors in your career. https://learn.microsoft.com/fr-fr/microsoft-365/security/office-365-security/email-authentication-dmarc-configure?view=o365-worldwide

Configurer SPF pour empÃªcher lâusurpation - Office 365. (n.d.). Microsoft Learn: Build skills that open doors in your career. https://learn.microsoft.com/fr-fr/microsoft-365/security/office-365-security/email-authentication-spf-configure?view=o365-worldwide

Protocole TLS (Transport Layer Security). (n.d.). Microsoft Learn: Build skills that open doors in your career. https://learn.microsoft.com/fr-fr/windows-server/security/tls/transport-layer-security-protocol




