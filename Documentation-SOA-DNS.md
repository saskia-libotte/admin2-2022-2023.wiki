# SOA Resolver DNS
## Organisation des configurations
Les fichiers de configuration du SOA sont trouvable dans (lient).<br> 
On peut y retrouver : 
* un Dockerfile dans le quel nous avons choisi de d'utiliser une image ubuntu/bind9 maintenu par [Canonical](https://hub.docker.com/u/ubuntu).
>Elle reçoit les mises à jour de sécurité et offre la dernière combinaison de Bind9 et Ubuntu.
* un fichier `named.conf` dans le quel on renseigne d'abord les options globales du serveurs (dossier de travail, le fichier PID, les IP écoutées et les IP autorisées à faire des requêtes). Ensuite on renseigne les différentes zones que gérent le serveur. 
* un ficher `reverse.lab`
* un fichier `woodytoys.lab`

## Mise à jour
## Erreurs fréquentes
## Troubleshooting
