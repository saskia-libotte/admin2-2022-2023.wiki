### Auteur ✍️ 
Saskia Libotte

### Groupe 👥 
2TM-MES-2

## 1. Identification des biens à protéger [1]()
De nos jours plus qu’avant la sécurité de l'infrastructure réseau est plus qu’indispensable pour garantir la sécurité des utilisateurs et de leurs données mais aussi la réputation de l’entreprise. Pour le DNS de la société Woody Toys les biens à protéger sont donc les suivants  :
* les résolveurs et les soa
* les records
* les employés de l’entreprise
* le trafic DNS 
* le nom de domaine

## 2. Identification des failles et menaces qui en découlent [2](), [3](), [6]()

* usurpation d’identité (ID spoofing) : L'attaquant falsifie l'adresse IP source ou d'autres informations d'identification dans une requête DNS pour tromper le serveur DNS et potentiellement rediriger ou intercepter le trafic.

* Empoisonnement de cache (Cache Poisoning) : L'attaquant injecte de fausses informations dans le cache DNS d'un serveur, redirigeant ainsi les utilisateurs vers des sites Web malveillants ou manipulant le trafic réseau.

* Tunnelling DNS : L'attaquant utilise le protocole DNS pour contourner les restrictions de sécurité et transférer des données malveillantes de manière clandestine.

* Détournement de DNS (DNS hijacking) : L'attaquant modifie les paramètres DNS légitimes, redirigeant ainsi les utilisateurs vers des sites Web malveillants et compromettant leur sécurité.

* Attaque par déni de service (DoS) et déni de service distribué (DDoS) : Les attaques DoS et DDoS inondent le serveur DNS avec une quantité excessive de trafic, entraînant une interruption des services DNS et une indisponibilité des ressources.


## 3. Classification des risques [3](), [4](), [5](), [6]()
|   Menace    |  Probabilité  |    Impact    | Estimation du risque |  Contre-mesure  |
|-------------|--------------|--------------|----------------------|-----------------|
| ID spoofing |     Faible à Moyenne  |   Élevé      |       Moyenne        |  DNSSEC  |
| Cache Poisoning |  Moyenne   |   Élevé     |       Moyenne         |  DNSSEC et filtres de trafic  |
| Tunnelling DNS |    Faible à Moyenne  |   Moyen      |       Faible à Moyenne        |  surveillance du trafic DNS et pare-feu |
| DNS hijacking |      Faible à Moyenne  |   Élevé      |      Moyenne        |  DNSSEC    |
| DoS ou DDoS  |     Élevé   |   Élevé      |       Élevé         | pare-feu et filtres de trafic |

Cette classification résulte d’un résumé des différentes classifications des attaques que l’on peut retrouver dans les documents disponibles en bibliographie. 

## 4. Contre-mesures possibles [3](), [4](), [5](), [6](), [7]()
* Mise à jour du service: 
Une mise à jour fréquente du logiciel permet d’installer les nouvelles corrections des failles de sécurité et des bugs. 
* DNSSEC: peut être mis en place contre les menaces suivantes
  * ID spoofing en utilisant des signatures numériques pour vérifier l'authenticité des réponses DNS.
  * Cache poisoning en signant numériquement les enregistrements DNS pour garantir leur authenticité.
  * DNS hijacking en vérifiant l'authenticité des réponses DNS et détecte les modifications non autorisées

* DNS over TLS ou HTTPS: peut être mis en place contre les menaces suivantes
  * ID spoofing et  Cache poisoning en chiffrant les requêtes DNS pour empêcher l'interception et la modification des informations d'identification.	
  * DNS tunneling en  détectant et à bloquant les tentatives de tunneling DNS. 

* un pare-feu: 
  * ID spoofing, Cache poisoning, DoS et DDoS en filtrant les requêtes DNS provenant de sources non autorisées ou présentant des signes d'usurpation d'identité.
  * DNS hijacking en surveillant les changements de configuration DNS et en alertant en cas de détournement suspect.

* Filtrage DNS: 
  * ID spoofing et DNS hijacking en filtrant le trafic DNS en fonction de règles ou de listes noires pour bloquer les requêtes suspectes ou malveillantes.
  * Cache poisoning et DNS hijacking en bloquant les requêtes DNS vers des domaines malveillants connus.

* Limitation des requêtes DNS: 
  * DoS et DDoS en limitant le nombre de requêtes DNS par utilisateur ou par adresse IP. 

* Surveillance du trafic DNS: 
  * Quelque soit l'attaque en détectant et repèrant  les activités suspectes ou malveillantes et permet de prendre des mesures appropriées.

## 5. Documentation des risques résiduels

## 6. Configuration du DNSSEC  [8]()
Afin d'empêcher le transfert de zone avec bind, il faut ajouter la ligne suivante dans le fichier `named.conf`
```
allow-transfer { none; };
```
Enusite dans le même ficher ajouter les lignes suivantes afin d'activer le DNSSEC:
```
dnssec-enable yes;
dnssec-validation yes;
```

Et pouir finir on va générer des clé KSK et ZSK, signer numériquemen la zone, effectuer une requête DNS pour obtenir les enregistrements DNSKEY de la zone de domaine signée et on finit par redémarrer le service DNS pour appliquer les modifications.
```
cd /etc/bind

dnssec-keygen -a RSASHA256 -b 1024 -n ZONE mmes-2.ephec-ti.be

dnssec-keygen -a RSASHA256 -b 1024 -n ZONE -f KSK mmes-2.ephec-ti.be

cat Kmmes-2.ephec-ti.be.+008+*.key >> mmes-2.ephec-ti.be

dnssec-signzone -t -g -o mmes-2.ephec-ti.be -k Kmmes-2.ephec-ti.be.+008+*.private mmes-2.ephec-ti.be

dig DNSKEY mmes-2.ephec-ti.be @192.168.0.9 +multiline

service named restart
```

## 7. Sources
1. [cahier des charge du projet](https://moodle.ephec.be/course/view.php?id=12127) : version du 9 février 2023, consulté le 22 mai
2. [Synthèse et références pour la théorie](https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=76304) : version de l'année académique 2022-2023, consulté le 22 mai
3. [Four major DNS attack types and how to mitigate them](https://bluecatnetworks.com/blog/four-major-dns-attack-types-and-how-to-mitigate-them/) : version du 1 mai 2023, consulté le 22 mai
4. [Top DNS Attack Types and How to Prevent an Attack](https://cloudinfrastructureservices.co.uk/top-10-dns-attack-types-and-how-to-prevent-an-attack/) : version du 1 septembre 2022, consulté le 22 mai
5. [DNS : types d’attaques et techniques de sécurisation](https://www.afnic.fr/wp-media/uploads/2021/01/DNS-types-dattaques-et-techniques-de-se%CC%81curisation.pdf) : version de juin 2009, consulté le 22 mai
6. [Guide de sécurité DNS](https://www.varonis.com/fr/blog/guide-de-securite-dns) : version d'avril 2021, consulté le 22 mai
7. [Qu'est-ce que le filtrage DNS ?](https://www.cloudflare.com/fr-fr/learning/access-management/what-is-dns-filtering/) : version N/A, consulté le 22 mai
9. [How To Setup DNSSEC on an Authoritative BIND DNS Server](https://www.digitalocean.com/community/tutorials/how-to-setup-dnssec-on-an-authoritative-bind-dns-server-2) : version du 19 mars 2014, consulté le 25 mai