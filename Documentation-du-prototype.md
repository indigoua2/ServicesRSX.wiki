# Guide de maintenance
```Le guide de maintenance explique comment mettre à jour et configurer adéquatement un VPS vierge (ex : mises à jour des packages, installation de Docker, organisation des fichiers, gestion des utilisateurs, …)```


Les différents fichiers se retrouvent dans [[Services|https://github.com/indigoua2/ServicesRSX/tree/main/Services]]. Dans ce répertoire vous allez trouver 3 sous-répertoires, qui représentent les différentes zones ; ```DMZ```, ```INTERNE```, et ```USER```. Chaque zone contient d'autres répertoires, qui représentent les services déployés dans la zone, et chacun d'eux possède donc les différents fichiers de configuration nécessaires :

* DMZ
    * SOA-EXT
        * Le fichier named.conf contenant les directives de notre SOA.
        * Le fichier l2-1.ephec-ti.be qui contient les RR de la zone ainsi que les informations nécéssaire pour la délégation.
        * Dockerfile
    * VOIP
    * WEB
    * docker-compose.yml
* INTERNE
    * DB
    * ERP
    * RESOLVER
    * SOA-INTERNE
    * docker-compose.yml
* USER
    * Atelier
        * Dockerfile
        * atelier.yml
    * Commerciaux
    * Compta
    * Direction
    * Secretariat



# Guide de déploiement
```Le guide de déploiement explique clairement comment déployer chaque service sur un VPS vierge (idéalement : une commande docker run ou docker-compose up). + La procédure de déploiement est simple et fonctionnelle (démo)```


# Bind

* Installer Bind9
    1. sudo apt-get install bind9 <br>
	→ installer bind
    2. sudo apt install bind9-doc dnsutils resolvconf ufw python-ply-doc <br>
	→ ?
    3. ps -ef | grep named <br>
        → vérifier que le processus named est bien initialisé)
    4. netstat -ltnu | grep :53 <br>
        → vérifier que le service dns écoute bien sur le port 53)

* Implémenter Bind9 (avec les différents fichiers de configuration et de zone) en tant que SOA
    * Modifier le fichier named.conf.options en précisant les instructions adéquates
        1. cd /etc/bind/ <br>
	    → aller dans le bon répertoire
        2. sudo nano named.conf.options <br>
	    → modifier named.conf.options avec les informations nécessaires

    * Créer le fichier de zone l2-1.ephec-ti.be dans le répertoire master et y mettre les instructions adéquates
        1. sudo mkdir master <br>
	    → créer un nouveau répertoire 'master' dans le répertoire /etc/bind
        2. cd master <br>
	    → s'y rendre
        3. sudo nano l2-1.ephec-ti.be <br>
	    → créer le fichier de zone en y plaçant les informations adéquates

    * Créer le fichier reverse 0.16.172.in-addr.arpa dans le répertoire master et y mettre les instructions adéquates
        1. sudo nano 0.16.172.in-addr.arpa <br>
	    → créer le fichier de zone en y plaçant les informations adéquates, toujours dans le dossier master

    * Préciser les deux fichiers de zone créés dans le named.conf.default-zones

* cd ..
* sudo nano named.conf.default-zones



# COMMANDES DOCKER 

	docker ps -a
		vérifier si il y a des containers qui tournent (si up, besoin d'abord de stopper avant de supprimer)

	docker stop nom_container
		stop le container 
		
	docker rm nom_container 
		supprime le container 
		
	docker images 
		afficher les images 

	docker rmi nom_image 
		supprime l'image
		
	docker-compose up -d 
		démarrer tous les volumes/containers qui se trouvent le dans le docker compose
		
	docker exec -ti source ping destination
		faire un ping de la source vers la destination

	docker-compose -f filename.yml up -d
		pour lancer le dockercompose avec le filename précisé