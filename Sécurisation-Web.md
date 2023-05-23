# Risques de sécurité et contre-mesures

## tableau récapitulatif
Faille| contre mesure| détail
 ---- | ------------ | -------- |
Man in the middle | let's Encrypt | crypté le message afin d'assurer sa fiabilité
attaque DDOS | AWS Shield ou reverse proxy | empecher le DDOS et ainsi ardé le service disponible
info DB | utiliser des mdp déja écrits quelque part | empêche l'utilsation des mot de passe


## Man in the middle
L'attaque se produit quand un attaquant arrive à se positionner comme relai entre le serveur et le client. À partir de ce moment l'attaquant peut récolter toutes les données échangées et même les altérées. Pour prévenir de cette attaque on peut mettre en place le protocole HTTPS qui permet d'avoir une authentification et un chiffrement des données échangées entre le serveur et le client.

## Attaque DDos
Une attaque DDos vise à ralentir voir stopper un service en le submergeant de requêtes. Cette attaque a bien évidemment un grand impacte pour l'entreprise car elle peut stopper son activité pendant un temps.

## Infos sur la base de données
Les mots de passes de notre base de données ne peuvent pas être mis sur github. Pour éviter cela on peut utiliser les docker secrets.

## Base de données accéssible par Internet
Une attaque bruteforce sur la base de données pourrait compromettre les données de l'entreprise. C'est pourquoi il faut restreindre l'accès à la base de données le plus possible. On peut faire cela par la mise en place d'un firewall au niveau de la trusted zone, où se trouve la base de données.

# Configurations misent en place

## Man in the middle
On a mis en place des certificats validés par Let's Encrypt.

* Installer certbot grâce à la commande `apt install certbot`
* Obtenir les certificats valides 
> * `/var/www/html# certbot --apache`
> * sélectionné l'environnement ou on veux activer HTTPS

## Attaque DDos
Pour se proteger des attaques DDos on pourrait utiliser AWS Shield, une solution proposée par Amazon. Ou encore on pourrait utiliser un reverse proxy filtrant les requêtes vers notre serveur web.

## Infos sur la base de données

* Création de fichiers textes contenant les mots de passe.
* Utiliser des secrets dans docker-compose en indiquant le chemin vers les fichiers txt.
* Supprimer les fichier textes.

![Image des secrets dans le docker-compose.yml](https://github.com/simonNolf/Admin2/blob/main/secrets_docker-compose.png) 


## Base de données accéssible par Internet
* Passer la base de données dans la Trusted Zone (server 176.96.231.179)
* Paramètres par défault `sudo ufw default deny incoming` `sudo ufw default allow outgoing`
* Ouvrir les ports utiles `sudo ufw allow from 188.166.60.206 to any port 3306` `sudo ufw allow from 127.0.0.1 to any port 3306`
* Lancer le firewall `sudo ufw enable`

# Source
* How to Protect Against DDoS Attacks. (2022). Retrieved 3 May 2022, from https://www.freecodecamp.org/news/protect-against-ddos-attacks/
* PHP mysqli prepare() Function. (2022). Retrieved 3 May 2022, from https://www.w3schools.com/php/func_mysqli_prepare.asp
* How To Set Up a Firewall with UFW on Ubuntu 20.04 | DigitalOcean. (2022). Retrieved 3 May 2022, from https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-20-04
* Tutorial - Enable HTTPS on Apache [ Step by step ]. (2022). Retrieved 3 May 2022, from https://techexpert.tips/apache/enable-https-apache/
* How to enable HTTPS protocol with Apache 2 on Ubuntu 20.04. (2022). Retrieved 3 May 2022, from https://www.arubacloud.com/tutorial/how-to-enable-https-protocol-with-apache-2-on-ubuntu-20-04.aspx
*  (2022). Retrieved 3 May 2022, from https://www.youtube.com/watch?v=Ei-ah2ruEkM