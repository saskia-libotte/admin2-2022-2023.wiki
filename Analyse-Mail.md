#Auteur
Pauline Vanderhulst <br> 
#Groupe
2TM-MES-2** <br>

La société Woodytoys possède deux adresses mail de référence. <br>
<br>
•	L’adresse mail du secrétariat: [contact@tl2-2.ephec-ti.be](mailto:contact@tl2-2.ephec-ti.be)<br>
•	L’adresse mail des commerciaux: [b2b@tl2-2.ephec-ti.be](mailto:b2b@tl2-2.ephec-ti.be)<br>
<br>


En plus de ces deux adresses mail, chaque employé se voit attribuer une adresse mail professionnelle: [nom.prenom@woodytoys.be](mailto:nom.prenom@woodytoys.be)

Le serveur mail est placé dans la DMZ et est placé derrière un pare-feu, il peut communiquer avec le monde extérieur. Le pare-feu est configuré pour n'autoriser que les connexions entrantes et sortantes nécessaires au bon fonctionnement de notre serveur de messagerie. Cela protège notre serveur de messagerie des attaques externes et lui permet de communiquer avec le monde extérieur. ( voir schéma dans l'analyse web ) 

# Eléments à mettre en place
-	Permettre d'envoyer des e-mails à un serveur à partir d'un poste client situé dans l'entreprise  grâce à un système d'envoi d'e-mails à distance,  ainsi que du domicile ou en déplacement. Le serveur doit donc être accessible de l'extérieur.

-	Stocker les courriers sur un serveur mail.

-	Pouvoir consulter ses mails à distance qui sont stockés sur le serveur à partir d’un poste client au sein de l’entreprise, ainsi que de chez eux ou en déplacement. Par conséquent, le serveur doit également être accessible de l'extérieur pour visualiser les e-mails.

-	Chiffrer la lecture et l'envoi des e-mails.

# Solutions possibles
### MTA (Mail Transfer Agent)
-	Qmail : Il permet de mettre en place un service SMTP permettant l’envoi de courriels.
-	Sendmail : Descendant du logiciel ARPANET Delivermail, Sendmail est un programme très flexible qui prend en charge une variété de méthodes d'envoi et de livraison d'e-mails, y compris le populaire SMTP. 
-	Postfix : Il gère la livraison du courrier et est conçu pour être une alternative plus rapide, plus facile à gérer et plus sécurisée à l'historique de Sendmail. 

### MDA ( Mail Delivery Agent )
-	Procmail : est un agent de distribution de courrier pour filtrer le courrier entrant. Par exemple : Suppression des spams, filtrage par expéditeur, etc. 
-	Dovecot : est un serveur IMAP et POP3 pour les systèmes d'exploitation Unix et leurs dérivés, conçu pour garantir la sécurité. Il prend en charge les formats de boîtes aux lettres mbox et Maildir. 
-	Cyrus : est un serveur de messagerie (MDA) conçu pour une fiabilité et une évolutivité optimales et est principalement utilisé pour gérer des comptes de messagerie à très haut volume. 


### MUA ( Mail User Agent )
-	Mutt : Mutt prend en charge plusieurs formats de boîtes aux lettres, notamment Maildir et Mbox. Il prend également en charge plusieurs protocoles (dont POP3 et IMAP). 
-	Alpine : est un client de messagerie créé par l'Université de Washington. Il est basé sur Pine, mais contrairement à Pine, il s'agit d'un logiciel libre distribué sous la licence Apache. 

### MRA ( Mail Retrieval Agent )
-	Fetchmail : est un utilitaire logiciel open source pour les systèmes d'exploitation compatibles POSIX utilisé pour récupérer les e-mails des serveurs de messagerie POP3, IMAP ou ODMR distants vers le système local d'un utilisateur.
-	Dovecot : est un serveur IMAP et POP3 pour les systèmes d'exploitation Unix et leurs dérivés, conçu pour garantir la sécurité. Il prend en charge les formats de boîtes aux lettres mbox et Maildir. 
-	Getmail est un simple agent de récupération de courrier destiné à remplacer fetchmail implémenté en Python. Peut récupérer les e-mails des serveurs POP3 et IMAP4.

# Tableau récapitulatif 
|Logiciel| Protocole | Windows / linux  | IPV6 |
| :---------------: |:---------------:|:-----:|:-----:|
| Qmail  |  SSL - SMTP - IMAP        |  Linux |Non |
| Postfix | SSL - SMTP - TLS      |  Linux |Oui |
| Sendmail | SMTP |   Linux  | Oui |
| Procmail| SMTP       |   Linux |Non |
| Cyrus| SSL - POP - IMAP|  Linux |Oui |
| Mutt| SMTP -POP - IMAP  |    Linux |Oui|
| Dovecot| SSL - POP - IMAP |    Linux  |Oui |
| Getmail| POP - IMAP|    Linux |Oui |
| Fetchmail| POP - IMAP  |  Linux |Oui |


# Choix des technologies : 
Nous avons choisi Postfix, car il offre une sécurité renforcée. Grâce à une communauté importante et active sur le Web, Postix fournit une documentation complète pour aider à la mise en œuvre.<br>
Postfix ne gère que le protocole SMTP, on a donc également besoin d'un service qui gère les protocoles IMAP et POP. Pour cela,  nous avons décidé d'utiliser Dovecot, qui est un excellent complément au service Postfix. <br>
Il est très populaire et sa sécurité comprend plusieurs protocoles, dont SSL. <br>
<br>
Nous avons choisi Mutt parce qu'il est facile et rapide d'envoyer et de lire des e-mails. Il est facile à gérer. Il prend également en charge plusieurs protocoles (dont POP3 et IMAP).

### Ce que nous devons configurer : 
-	Installation et configuration du serveur mail Postfix (SMTP) et Dovecot (POP3/IMAP) et Mutt
-	Définir un nom de domaine pour le service mail.
-	Attribution des adresses mails pour les employés et les différents services.
-	Stocker les informations d’accès des utilisateurs dans la base de données (adresses mail, mots de passe cryptés,...).
-	Chiffrement du mail lors de l’envoi et de sa réception.
-	Mettre en place un filtre anti-spam (SpamAssassin).
-	Tester l’envoi et la bonne réception d’un mail en local et en externe.

# Logiciel

Nous aurons des services qui seront sur deux serveurs différents, celui de la gestion des mails via SMTP et celui où on les consulte via POP ou IMAP.

Pour la gestion des mails, comme mentionné ci dessus nous utilisons Postfix. Postfix a une utilisation des ressources faibles ce qui est bien pour le maintien de ses promesses envers l'écologie. De plus, Postfix est compatible avec Docker , et il est possible de l'exécuter dans un conteneur Docker. Cependant, pour assurer le bon fonctionnement et la sécurité du service, il est important de prendre les précautions nécessaires lors de l'exécution de Postfix dans des conteneurs Docker. 

Pour la consultation nous utilisons Dovecot qui est très simple d'utilisation. Dovecot est compatible avec Docker, et des images Docker officielles et personnalisées sont disponibles pour exécuter Dovecot dans des conteneurs Docker. Cependant, il est important de prendre les précautions nécessaires pour s'assurer que Dovecot fonctionne correctement et est sécurisé dans les conteneurs Docker. 




# Bibliographie
- Wikipédia, [User Agent](https://fr.wikipedia.org/wiki/User_agent), 15 octobre 2022, consulté le 05 mars 2023
- Wikipédia, [Mail retrieval agent](https://en.wikipedia.org/wiki/Mail_retrieval_agent), 14 Janvier 2023, consulté le 05 mars 2023
- Wikipédia, [Dovecot](https://fr.wikipedia.org/wiki/Dovecot), 26 janvier 2021, consulté le 05 mars 2023
- Wikipédia, [Fetchmail](https://fr.wikipedia.org/wiki/Fetchmail), 15 février 2022, consulté le 05 mars 2023
- Wikipédia, [Getmail](https://en.wikipedia.org/wiki/Getmail), 13 Mars 2023, consulté le 05 mars 2023
- Wikipédia, [Alpine](https://fr.wikipedia.org/wiki/Alpine_(logiciel)), 1 novembre 2019, consulté le 05 mars 2023
- Wikipédia, [Mutt](https://fr.wikipedia.org/wiki/Mutt), 6 mai 2021, consulté le 05 mars 2023
- Wikipédia, [Postfix](https://fr.wikipedia.org/wiki/Postfix),  22 avril 2022, consulté le 05 mars 2023
- Wikipédia, [Cyrus](https://fr.wikipedia.org/wiki/Cyrus_(logiciel)), 29 août 2019, consulté le 05 mars 2023

