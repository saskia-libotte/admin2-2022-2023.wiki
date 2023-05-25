# SOA Resolver DNS
## Organisation des configurations

Les fichiers de configuration du __SOA__ sont trouvables dans [SOA](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_interne/soa).<br> 
On peut y retrouver : 
* un `Dockerfile` dans le quel nous avons choisi de d'utiliser une image ubuntu/bind9 maintenu par [Canonical](https://hub.docker.com/u/ubuntu).
>Elle reçoit les mises à jour de sécurité et offre la dernière combinaison de Bind9 et Ubuntu.
* un fichier `named.conf` dans lequel on renseigne d'abord les options globales du serveur ( répertoire de cache, autorisations de requête, autorisations de récursion et adresses IP à écouter.). Ensuite, on renseigne les différentes zones pour le serveur DNS (Zone "." permet la résolution DNS. Zone "localhost" permet la résolution des nons locaux. Zone "127.in-addr.arpa" permet la résolution des IP en noms de domaines. Zone "woodytoys.lab". Zone "1.20.172.in-addr.arpa" permet la résolution des IP internes en noms de domaines.)
* un fichier `woodytoys.lab` qui contient les ressources records de la zone.
* un fichier `reverse.lab` qui contient les PTR de la zone.

Les fichiers de configuration du __Resolver__ sont trouvables dans [Resolver](https://github.com/saskia-libotte/admin2-2022-2023/tree/main/reseau_interne/resolver).<br> 
On peut y retrouver : 
* un `Dockerfile` dans le quel nous avons choisi de d'utiliser une image ubuntu/bind9 maintenu par [Canonical](https://hub.docker.com/u/ubuntu).
>Elle reçoit les mises à jour de sécurité et offre la dernière combinaison de Bind9 et Ubuntu.
* un fichier `named.conf` dans lequel on renseigne d'abord les options globales du serveur ( répertoire de cache, autorisations de requête, autorisations de récursion et adresses IP à écouter.). Ensuite, on renseigne les différentes zones pour le serveur DNS (Zone "." permet la résolution DNS. Zone "localhost" permet la résolution des nons locaux. Zone "127.in-addr.arpa" permet la résolution des IP en noms de domaines. Zone "woodytoys.lab". Zone "1.20.172.in-addr.arpa" permet la résolution des IP internes en noms de domaines.)


## Mise à jour
## Erreurs fréquentes
## Troubleshooting
