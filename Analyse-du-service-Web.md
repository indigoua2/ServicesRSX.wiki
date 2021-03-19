# Analyse du service

## Besoins techniques

### Cahier des charges

“La vente des produits s’effectue uniquement en B2B (revendeurs). La gestion des contacts clients, des commandes, des stocks et l’organisation de la production est gérée par un outil ERP Web uniquement accessible sur le réseau interne. L’entreprise dispose également d’un portail Web public présentant ses produits (www.woodytoys.be), et d’un site de vente en ligne réservé aux revendeurs (b2b.woodytoys.be). Le code source de ces trois sites est préexistant, il s’agit d’un site statique en HTML/CSS pour le site vitrine, et de sites dynamiques en PHP/MySQL pour l’ERP et le site de vente en ligne.”

### Eléments techniques

* Mise en place d'une base de données MySQL
* Mise en place s'un serveur web et d'une application générant les pages web (PHP)
* Mise en place du site b2b.woodytoys.be
* Mise en place du site www.woodytoys.be

## Solutions possibles

Parmi les nombreux serveurs web existants on retrouve Apache, NGINX et Lighthttpd[*](https://ns1.com/resources/bind-dns-pros-cons-and-alternatives) : 
| Apache[*](https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache/)  | NGINX[*](https://www.monitis.com/blog/nginx-vs-lighttpd/) | LightTPD[*](https://www.monitis.com/blog/nginx-vs-lighttpd/)|
| :--------------- | :--------------- | :--------------- |
| + Très populaire  | + Léger | + Léger |
| + Flexibilité de configuration | + Polyvalent | + Polyvalent  |
| + Installation / activation / désactivation de modules sans modifier les fichiers de configuration  | + Facilement configurable |+ Facilement configurable |
| + Open-source   | + Rapide | + Monothread (peu de consommation de mémoire) |
|+ Mise à jour régulière | + Beaucoup de documentation | + Utilisé par Youtube et Wikipedia |
| + Flexible | | |
|+ Multiplateforme | |
|- Trop d’options de configuration| | |
|- Problèmes de performances sur les sites web avec un énorme trafic | | |

## Solution choisie + détails

Pour le web server, nous avons décidé d'utiliser Apache qui est un des servers web les plus populaire. Les avantages repris plus haut nous ont permis de réaliser notre choix. La documentation est primordiale dans le cadre du projet, celle-ci nous permettra de bien implémenter notre server et nous aidera en cas de bug. Les inconvénients d'un sevrer Apache ne sont pas conséquents dans le cadre du projet.[*](http://www.jdfineart.com/avantages-et-inconvenients-a-chargement-du-serveur-apache-24.html)

## Etapes de configuration

- [ ] Installer Apache avec php5 (module PHP), php5-dev (fichiers de développements nécessaires pour certains modules), php5-gd (librairie GD, pour manipuler les images) et apache2-utils (quelques utilitaires)[*](http://fabienveyrat.fr/serveur/configurer-serveur-web-debian/)
- [ ] Configurer Apache :
  - [ ] Adresses et ports
  - [ ] Sécurité
  - [ ] Virtual hosts
- [ ] Installer et configurer le serveur SFTP (transfert de fichiers sécurisé)[*](https://memo-linux.com/mettre-en-place-un-serveur-sftp-sous-debian-8/)
- [ ] Installer et configurer le serveur MySQL
  - [ ] Sécuriser l'installation :
    - [ ] Enlever l'accès anonyme
    - [ ] Empêcher l'accès root depuis un autre ordinateur
    - [ ] Supprimer la base de donnée de test et son accès
    - [ ] Changer le mot de passe
- [ ] Installer et configurer PhpMyAdmin (permet la création d'utilisateurs avec privilèges sur la base de données)[*](http://sdz.tdct.org/sdz/apprenez-a-installer-un-serveur-web-sous-debian.html)

<h6>Toutes les sources peuvent être retrouvées [[ici|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-Web]].</h6>