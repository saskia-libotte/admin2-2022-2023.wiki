## Identification des biens à protéger 
De nos jours plus qu’avant la sécurité de l'infrastructure réseau est plus qu’indispensable pour garantir la sécurité des utilisateurs et de leurs données mais aussi la réputation de l’entreprise. Pour le DNS de la société Woody Toys les biens à protéger sont donc les suivants [1]() :
* les résolveurs et les soa
* les records
* les employés de l’entreprise
* le trafic DNS 
* le nom de domaine

## Identification des failles et menaces qui en découlent [2](),[3]()

* usurpation d’identité (ID spoofing) : L'attaquant falsifie l'adresse IP source ou d'autres informations d'identification dans une requête DNS pour tromper le serveur DNS et potentiellement rediriger ou intercepter le trafic.

* Empoisonnement de cache (Cache Poisoning) : L'attaquant injecte de fausses informations dans le cache DNS d'un serveur, redirigeant ainsi les utilisateurs vers des sites Web malveillants ou manipulant le trafic réseau.

* Tunnelling DNS : L'attaquant utilise le protocole DNS pour contourner les restrictions de sécurité et transférer des données malveillantes de manière clandestine.

* Détournement de DNS (DNS hijacking) : L'attaquant modifie les paramètres DNS légitimes, redirigeant ainsi les utilisateurs vers des sites Web malveillants et compromettant leur sécurité.

* Attaque par déni de service (DoS) et déni de service distribué (DDoS) : Les attaques DoS et DDoS inondent le serveur DNS avec une quantité excessive de trafic, entraînant une interruption des services DNS et une indisponibilité des ressources.


## Classifications des risques [4](), [5](), [7]()
|   Menace    |  Probabilité  |    Impact    | Estimation du risque |  Contre-mesure  |
|-------------|--------------|--------------|----------------------|-----------------|
| ID spoofing |     Faible à Moyenne  |   Élevé      |       Moyenne        |  DNSSEC  |
| Cache Poisoning |  Moyenne   |   Élevé     |       Moyenne         |  DNSSEC et filtres de trafic  |
| Tunnelling DNS |    Faible à Moyenne  |   Moyen      |       Faible à Moyenne        |  surveillance du trafic DNS et pare-feu |
| DNS hijacking |      Faible à Moyenne  |   Élevé      |      Moyenne        |  DNSSEC    |
| DoS ou DDoS  |     Élevé   |   Élevé      |       Élevé         | pare-feu et filtres de trafic |

Cette classification résulte d’un résumé des différentes classifications des attaques que l’on peut retrouver dans les documents disponibles en bibliographie. 

## Contre-mesures possibles [8](), [9]()
* Mise à jour du service: 
Une mise à jour fréquente du logiciel permet d’installer les nouvelles corrections des failles de sécurité et des bugs. 
* DNSSEC: peut être mis en place contre les menaces suivantes
  * ID spoofing en utilisant des signatures numériques pour vérifier l'authenticité des réponses DNS.
  * Cache poisoning en signant numériquement les enregistrements DNS pour garantir leur authenticité.
  * DNS hijacking en vérifiant l'authenticité des réponses DNS et détecte les modifications non autorisées

* DNS over TLS ou HTTPS: peut être mis en place contre les menaces suivantes
  * ID spoofing et  Cache poisoning en chiffrant les requêtes DNS pour empêcher l'interception et la modification des informations d'identification	
  * DNS tunneling en  détectant et à bloquant les tentatives de tunneling DNS 

* un pare-feu: 
  * ID spoofing, Cache poisoning, DoS et DDoS en filtrant les requêtes DNS provenant de sources non autorisées ou présentant des signes d'usurpation d'identité
  * DNS hijacking en surveillant les changements de configuration DNS et en alertant en cas de détournement suspect.

* Filtrage DNS: 
  * ID spoofing et DNS hijacking en filtrant le trafic DNS en fonction de règles ou de listes noires pour bloquer les requêtes suspectes ou malveillantes.
  * Cache poisoning et DNS hijacking en bloquant les requêtes DNS vers des domaines malveillants connus.

* Limitation des requêtes DNS: 
  * DoS et DDoS en limitant le nombre de requêtes DNS par utilisateur ou par adresse IP
* Surveillance du trafic DNS: 
  * Quelque soit l'attaque en détectant et repèrant  les activités suspectes ou malveillantes et permet de prendre des mesures appropriées.

## Documentation des risques résiduels

## Sources
1. [cahier des charge du projet](https://moodle.ephec.be/course/view.php?id=12127) version du 9 février 2023, consulté le 22 mai
2. [Synthèse et références pour la théorie](https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=76304) version de l'année académique 2022-2023, consulté le 22 mai