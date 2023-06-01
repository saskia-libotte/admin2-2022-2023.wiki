## Identification des biens à protéger 
De nos jours plus qu’avant la sécurité de l'infrastructure réseau est plus qu’indispensable pour garantir la sécurité des utilisateurs et de leurs données mais aussi la réputation de l’entreprise. Pour le DNS de la société Woody Toys les biens à protéger sont donc les suivants [1]() :
* les résolveurs et les soa
* les records §
* les employés de l’entreprise
* le trafic DNS 
* le nom de domaine
* et pour finir le registar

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
| Cache Poisoning |  Moyenne   |   Élevé     |       Moyenne         |  DNSSEC et mises à jour régulières des records  |
| Tunnelling DNS |    Faible à Moyenne  |   Moyen      |       Faible à Moyenne        |  surveillance du trafic DNS et pare-feu |
| DNS hijacking |      Faible à Moyenne  |   Élevé      |      Moyenne        |  DNSSEC    |
| DoS ou DDoS  |     Élevé   |   Élevé      |       Élevé         | pare-feu et filtres de trafic |

Cette classification résulte d’un résumé des différentes classifications des attaques que l’on peut retrouver dans les documents disponibles en bibliographie. 

## Contre-mesures possibles [8](), [9]()
* Mise à jour du service: 
Une mise à jour fréquente du logiciel permet d’installer les nouvelles corrections des failles de sécurité et des bugs. 
* DNSSEC: 
- salut 
- bonjour
* DNS over TLS/HTTPS: 
* un pare-feu: 
* Filtrage DNS: 
* Limitation des requêtes DNS: 
* Surveillance du trafic DNS: 

## Documentation des risques résiduels

## Bibliographie

