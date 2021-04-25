# Configuration

## Etat de fonctionnement
Cette page parle des différentes fonctionnalités configurées (cfr [[étapes|https://github.com/indigoua2/ServicesRSX/wiki/Analyse-du-service-Web#etapes-de-configuration]]). 


### Fonctionnalités qui fonctionnent :

<details>
<summary>Voir plus</summary>

- [x] Installer Apache avec php5 (module PHP), php5-dev (fichiers de développements nécessaires pour certains modules), php5-gd (librairie GD, pour manipuler les images) et apache2-utils (quelques utilitaires)[*](http://fabienveyrat.fr/serveur/configurer-serveur-web-debian/)

- [x] Configurer Apache :
  - [x] Adresses et ports
  - [x] Sécurité
  - [x] Virtual hosts

- [x] Installer et configurer le serveur MySQL
  - [ ] Sécuriser l'installation

</details>

### Fonctionnalités qui ne fonctionnent pas :

<details>
<summary>Voir plus</summary>

_rien_ 

</details>


## Fichiers de configuration

### Organisation des fichiers

Les fichiers de configuration pour le service _Web_ sont organisés de la manière suivante : 
* Les fichiers de configuration du **_WEB_**, qui se trouvent dans le répertoire [[WEB|https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ/WEB]].
   1. Le fichier [[apache2.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/apache2.conf]] contient la configuration générale de apache.
   2. Le fichier [[b2b.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/b2b.conf]] contient la configuration générale pour le site de *B2B*.
   3. Le fichier [[b2b.php|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/b2b.php]] contient le code html du site *B2B* ainsi que le php afin de rendre le html dynamique.
   4. Le fichier [[www.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www.conf]] contient la configuration générale pour le site de *WWW*.
   5. Le fichier [[www.html|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www.html]] contient le code du site *WWW*.
   6. Le fichier [[www-ssl.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www-ssl.conf]] contient la configuration générale pour rendre le site *WWW* accessible en https.

*  Les fichiers de configuration de la **_DB_**, qui se trouvent dans le répertoire [[DB|https://github.com/indigoua2/ServicesRSX/tree/main/Services/INTERNE/DB]]
   1. Le fichier [[db.sql|https://github.com/indigoua2/ServicesRSX/blob/main/Services/INTERNE/DB/db.sql]] contient la configuration générale de la base de données.


### Fichiers pour le WEB

<details>
<summary>Voir plus</summary>

Le **_WEB_** est configuré dans la DMZ. <br><br>
Il contient d'abord un premier fichier `apache2.conf`. Il s'agit du principal fichier de configuration du serveur Apache. Il contient les directives de configuration qui donnent au serveur ses instructions. Il provient de cette [[page-ci|https://gist.github.com/Zeokat/3b5c1273a7da48e1ad94]]. 

```shell
Mutex file:${APACHE_LOCK_DIR} default #Stockage du fichier de verouillage de sérialisation de l'acceptation sur un disque local
PidFile ${APACHE_PID_FILE} #Fichier dans lequel le serveur doit enregistrer son n° d'identification de processus quand il démarre (doit être défini dans le fichier /etc/apache2/envvars)
Timeout 300 #Nombre de secondes avant le dépassement du délai de réception et d'envoi
KeepAlive On #Autorise les connexions persistantes (plus d'une demande par connexion)
MaxKeepAliveRequests 100 #Nombre max de requêtes à autoriser pendant une connexion persistante. (nombre élevé = performances maximales)
KeepAliveTimeout 5 #Nombre de secondes à attendre pour la prochaine requête du même client sur la même connexion

#Paramètres définis dans le fichier /etc/apache2/envvars
User ${APACHE_RUN_USER}
Group ${APACHE_RUN_GROUP}

HostnameLookups Off #Enregistre seulement les adresses IP des clients (pas leurs noms)
ErrorLog ${APACHE_LOG_DIR}/error.log #Emplacement du fichier journal des erreurs si il n'y en a pas de précisé dans "<VirtualHost>"
LogLevel warn #Contrôle la sévérité des messages enregistrés dans le journal d'erreurs

#Inclut la configuration du module
IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

Include ports.conf #Inclut la liste des ports à écouter

#Définit le modèle de sécurité par défaut du serveur Apache2 HTTPD. 
<Directory />
        Options FollowSymLinks
        AllowOverride None
        Require all denied
</Directory>

<Directory /usr/share> #dossié utilisé par les applications web empaquetées dans Debian
        AllowOverride None
        Require all granted
</Directory>

<Directory /var/www/> #dossié qui peut être utilisé pour les répertoires locaux servis par le serveur web
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>

AccessFileName .htaccess #Nom du fichier à rechercher dans chaque répertoire pour des directives de configuration supplémentaires

#Permet d'éviter que les fichiers .htaccess et .htpasswd ne soient visualisés par les clients Web
<FilesMatch "^\.ht">
        Require all denied
</FilesMatch>

#Définition de certains surnoms de format à utiliser avec une directive CustomLog
LogFormat "%v:%p %h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" vhost_combined
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
LogFormat "%h %l %u %t \"%r\" %>s %O" common
LogFormat "%{Referer}i -> %U" referer
LogFormat "%{User-agent}i" agent

IncludeOptional conf-enabled/*.conf #Inclut des extraits génériques de déclarations
IncludeOptional sites-enabled/*.conf #Inclut les configurations des hôtes virtuels
```

Ensuite, le second fichier qu'on retrouve est le `b2b.conf`. Celui-ci permet de définir des instructions concernant le site web *b2b.ephec-ti.be*.

```shell	
<VirtualHost *:80> #Un hôte virtuel est créé pour chaque requête arrivant sur le port 80, toutes les ip arrivent sur le même site (* = toutes les adresses) (1)
	ServerAdmin c.sacre@students.ephec.be
	ServerName b2b.l2-1.ephec-ti.be
	DocumentRoot /var/www/b2b/ #Répertoire à partir duquel les fichiers du site seront servis

	<Directory /var/www/b2b/>
		Options -Indexes +FollowSymLinks 
		AllowOverride None #(2)
		Order allow,deny #précise que les règles allow seront traitées avant les règles deny (3)
		allow from all #donc ici tout client peut accéder au serveur web (3)
	</Directory>

	#Préciser les fichiers de log des erreurs Apache (4)
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```
([[1|https://stackoverflow.com/questions/51324958/what-is-the-meaning-of-star-in-virtualhost-80-in-apache]])
([[2|https://ma.ttias.be/avoid-allowoverride-all-in-apache-to-limit-disk-io-access/]])
([[3|https://serverfault.com/questions/310566/understanding-apache-order-and-allow-in-directory-directive]])
([4](https://www.xmodulo.com/apache-error-log-location-linux.html))

<br>

Un autre fichier qu'on y retrouve est le `b2b.php`. Ce dernier est une page HTML qui sera renvoyée lorsque les utilisateurs joindront le site *b2b.ephec-ti.be*. Le HTML contient du PHP afin de pouvoir aller chercher dynamiquement des données dans la base de données, qui se trouve dans la zone interne, et d'afficher celles-ci.

```shell	
<?php
	$connexion = mysqli_connect('ip', 'username', 'password', 'db_wt') or die('Erreur de connexion');
	#Précise l'ip sur laquelle aller chercher la DB + le port si nécessaire, le nom de l'utilisateur qui possède des permissions ainsi que son mot de passe, et le nom de la DB
	#Par soucis de sécurité, les informations confidentielles ne sont pas divulguées ici, juste la structure utilisée
?>

<html>
    <head>
    </head>
    <body>
        <h1> B2B </h1>
        <?php
            $requete1 = mysqli_query($connexion,'SELECT * FROM jeux;');
            #requete1 contient la reponse de la requête faite à la DB
            while($result = mysqli_fetch_row($requete1)) {
                print '<div>Titre : '.$result[0].'. Prix : '.$result[1].'</div>';
            };

             mysqli_close($connexion);
        ?>
    </body>
</html>
```

<br>

On retrouve également le fichier `www.conf`. Ce fichier permet de définir des instructions concernant le site *www.ephec-ti.be*.

```shell
<VirtualHost *:80> #Un hôte virtuel est créé pour chaque requête arrivant sur le port 80, toutes les ip arrivent sur le même site (* = toutes les adresses) (1)
	ServerAdmin c.sacre@students.ephec.be
	ServerName www.l2-1.ephec-ti.be
	DocumentRoot /var/www/ #Répertoire à partir duquel les fichiers du site seront servis
	Redirect permanent / https://www.l2-1.ephec-ti.be/ #Adresse vers laquelle sera redirigé le lien utilisé

	<Directory /var/www/>
		Options -Indexes +FollowSymLinks 
		AllowOverride None #(2)
		Order allow,deny #précise que les règles allow seront traitées avant les règles deny (3)
		allow from all #donc ici tout client peut accéder au serveur web (3)
	</Directory>

	#Préciser les fichiers de log des erreurs Apache (4)
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

	RewriteEngine on #On active la redirection
	RewriteCond %{SERVER_NAME} =www.l2-1.ephec-ti.be #Créer une variable globale qui contient l'adresse de notre site (5)
	RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent] #Précise l'ancienne chaine de caractère qui sera substituée par la nouvelle chaine de caractère précisée également (6)
</VirtualHost>
```
([[1|https://stackoverflow.com/questions/51324958/what-is-the-meaning-of-star-in-virtualhost-80-in-apache]])
([[2|https://ma.ttias.be/avoid-allowoverride-all-in-apache-to-limit-disk-io-access/]])
([[3|https://serverfault.com/questions/310566/understanding-apache-order-and-allow-in-directory-directive]])
([4](https://www.xmodulo.com/apache-error-log-location-linux.html))
([5](https://cwiki.apache.org/confluence/display/HTTPD/RewriteCond))
([6](https://cwiki.apache.org/confluence/display/httpd/RewriteRule))

<br>

Ensuite, l'avant dernier fichier qu'on retrouve dans le **_WEB_** est le `www.html`. Celui-ci contient le code HTML qui sera renvoyé aux utilisateurs lorsque ceux-ci accèderont au site *www.ephec-ti.be*.

```shell
<html>
	<head>
	</head>
	<body>
		<h1> WWW site statique </h1>
	</body>
</html>
```

<br>

Et pour finir, le dernier fichier qu'on retrouve est le `www-ssl.conf`. Ce dernier contient des instructions utiles quant à l'implémentation de l'HTTPS pour le site *www.ephec-ti.be*.

```shell	
#IfModules permet de produire une configuration basée sur des conditions (est ce que le module mod_ssl est chargé par Apache httpd, si oui alors on exécute) (7)
<IfModule mod_ssl.c> #mode_ssl.c = Cryptographie forte utilisant les protocoles Secure Sockets Layer (SSL) et Transport Layer Security (TLS) (8)
	<VirtualHost _default_:443> #en https cette fois / _default_ pour attraper les requêtes à destination d'une adresse non spécifiée (9)
		ServerAdmin c.sacre@students.ephec.be
		ServerName www.l2-1.ephec-ti.be
		DocumentRoot /var/www/ #Répertoire à partir duquel les fichiers du site seront servis

		#Options SSL nécessaires pour faire pointer Apache vers notre certificat et notre clé (10)
		SSLEngine on
		SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
		SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key

		<Directory /var/www/>
			Options -Indexes +FollowSymLinks 
			AllowOverride None #(2)
			Order allow,deny #précise que les règles allow seront traitées avant les règles deny (3)
			allow from all #donc ici tout client peut accéder au serveur web (3)
		</Directory>
			
		#Préciser les fichiers de log des erreurs Apache (4)
		ErrorLog ${APACHE_LOG_DIR}/error.log
		CustomLog ${APACHE_LOG_DIR}/access.log combined
	</VirtualHost>
</IfModule>
```
([[2|https://ma.ttias.be/avoid-allowoverride-all-in-apache-to-limit-disk-io-access/]])
([[3|https://serverfault.com/questions/310566/understanding-apache-order-and-allow-in-directory-directive]])
([[4|https://www.xmodulo.com/apache-error-log-location-linux.html]])
([[7|https://serverfault.com/questions/810202/what-does-ifmodule-do-in-htaccess]])
([[8|https://httpd.apache.org/docs/current/mod/mod_ssl.html]])
([[9|https://httpd.apache.org/docs/current/vhosts/examples.html]])
([[10|https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-20-04-fr]])

</details>


### Fichiers pour la DB

<details>
<summary>Voir plus</summary>

La **_DB_** utilisée par le Web est une base de données partagée avec l'Intranet. La BDD se trouve donc en zone interne, contrairemenet au Web. <br><br>
Elle comporte un unique fichier `db.sql`, que nous avons créé. Celui-ci contient un certain nombre de directives permettant de définir des options de configuration globales pour la base de données, ainsi que les données contenues dans cette DB.
Il faut donc y écrire les lignes suivantes ;


```shell
#Création des différents (5) utilisateurs qui pourront accéder à la DB (on ne voit ici que la structure utilisée, par soucis de sécurité on ne voit pas les informations confidentielles)
CREATE USER 'username'@'address' IDENTIFIED BY 'password';

#Création DB
CREATE DATABASE db_wt;

#Distribution des permissions à ces différents utilisateurs (toutes les permissions sont données dans notre cas, pour l'instant) (ce sont les mêmes adresses que précisées ci-dessus, mais encore une fois nous ne mettons que la strucure utilisée par soucis de sécurité)
GRANT ALL PRIVILEGES ON db_wt.*  TO 'username'@'address';

USE db_wt; #Lorsque les utilisateurs veulent accéder à la DB, ils accèdent directement à la bonne DB.

#Données injectées dans la DB
CREATE TABLE jeux(
    id_jeu INTEGER NOT NULL AUTO_INCREMENT,
    nom_jeu CHAR(40) NOT NULL,
    prix DECIMAL(5,2) NOT NULL,
    PRIMARY KEY(id_jeu)

);

INSERT INTO jeux (nom_jeu, prix)
VALUES ("cheval en bois", 32.50),
       ("guitarre", 43.00),
       ("arc a fleches", 9.99);

```

</details>

<h6>Toutes les sources utiles à la compréhension et l'installation des différents éléments présents dans le service web peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-Web]].</h6>