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
Les fichiers de configuration pour ce service se trouvent dans le répertoire [WEB](https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ/WEB).

Ils sont organisés de la manière suivante : 
* Les fichiers de configuration du **_WEB_**, qui se retrouvent dans le répertoire [[WEB|https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ/WEB]].
   1. Le fichier [[apache2.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/apache2.conf]] contient la configuration générale de apache.
   2. Le fichier [[b2b.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/b2b.conf]] contient la configuration générale pour le site de *B2B*.
   3. Le fichier [[b2b.php|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/b2b.php]] contient le code html du site *B2B* ainsi que le php afin de rendre le html dynamique.
   4. Le fichier [[www.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www.conf]] contient la configuration générale pour le site de *WWW*.
   5. Le fichier [[www.html|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www.html]] contient le code du site *WWW*.
   6. Le fichier [[www-ssl.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www-ssl.conf]] contient la configuration générale pour rendre le site *WWW* accessible en https.

*  Les fichiers de configuration de la **_DB_**, qui se retrouvent dans le répertoire [[DB|https://github.com/indigoua2/ServicesRSX/tree/main/Services/INTERNE/DB]]
   1. Le fichier [[db.sql|https://github.com/indigoua2/ServicesRSX/blob/main/Services/INTERNE/DB/db.sql]] contient la configuration générale de la base de données.


### Fichiers pour le WEB

<details>
<summary>Voir plus</summary>

Le **_WEB_** est configuré dans la DMZ. <br><br>
Il contient d'abord un premier fichier `apache2.conf`. Il s'agit du principal fichier de configuration du serveur Apache. Il contient les directives de configuration qui donnent au serveur ses instructions. Il provient de cette [[page-ci|https://gist.github.com/Zeokat/3b5c1273a7da48e1ad94]]. 

```shell
# The accept serialization lock file MUST BE STORED ON A LOCAL DISK.
Mutex file:${APACHE_LOCK_DIR} default

# PidFile: The file in which the server should record its process
# identification number when it starts.
# This needs to be set in /etc/apache2/envvars
PidFile ${APACHE_PID_FILE}

# Timeout: The number of seconds before receives and sends time out.
Timeout 300

# KeepAlive: Whether or not to allow persistent connections (more than
# one request per connection). Set to "Off" to deactivate.
KeepAlive On

# MaxKeepAliveRequests: The maximum number of requests to allow
# during a persistent connection. Set to 0 to allow an unlimited amount.
# We recommend you leave this number high, for maximum performance.
MaxKeepAliveRequests 100

# KeepAliveTimeout: Number of seconds to wait for the next request from the
# same client on the same connection.
KeepAliveTimeout 5

# These need to be set in /etc/apache2/envvars
User ${APACHE_RUN_USER}
Group ${APACHE_RUN_GROUP}

# HostnameLookups: Log the names of clients or just their IP addresses
# e.g., www.apache.org (on) or 204.62.129.132 (off).
# The default is off because it'd be overall better for the net if people
# had to knowingly turn this feature on, since enabling it means that
# each client request will result in AT LEAST one lookup request to the
# nameserver.
HostnameLookups Off

# ErrorLog: The location of the error log file.
# If you do not specify an ErrorLog directive within a <VirtualHost>
# container, error messages relating to that virtual host will be
# logged here.  If you *do* define an error logfile for a <VirtualHost>
# container, that host's errors will be logged there and not here.
ErrorLog ${APACHE_LOG_DIR}/error.log

# LogLevel: Control the severity of messages logged to the error_log.
# Available values: trace8, ..., trace1, debug, info, notice, warn,
# error, crit, alert, emerg.
# It is also possible to configure the log level for particular modules, e.g.
# "LogLevel info ssl:warn"
LogLevel warn

# Include module configuration:
IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

# Include list of ports to listen on
Include ports.conf

# Sets the default security model of the Apache2 HTTPD server. It does
# not allow access to the root filesystem outside of /usr/share and /var/www.
# The former is used by web applications packaged in Debian,
# the latter may be used for local directories served by the web server. If
# your system is serving content from a sub-directory in /srv you must allow
# access here, or in any related virtual host.
<Directory />
        Options FollowSymLinks
        AllowOverride None
        Require all denied
</Directory>

<Directory /usr/share>
        AllowOverride None
        Require all granted
</Directory>

<Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>

# AccessFileName: The name of the file to look for in each directory
# for additional configuration directives.  See also the AllowOverride
# directive.
AccessFileName .htaccess

# The following lines prevent .htaccess and .htpasswd files from being
# viewed by Web clients.
<FilesMatch "^\.ht">
        Require all denied
</FilesMatch>

# The following directives define some format nicknames for use with
# a CustomLog directive.
#
# These deviate from the Common Log Format definitions in that they use %O
# (the actual bytes sent including headers) instead of %b (the size of the
# requested file), because the latter makes it impossible to detect partial
# requests.
#
# Note that the use of %{X-Forwarded-For}i instead of %h is not recommended.
# Use mod_remoteip instead.
LogFormat "%v:%p %h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" vhost_combined
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
LogFormat "%h %l %u %t \"%r\" %>s %O" common
LogFormat "%{Referer}i -> %U" referer
LogFormat "%{User-agent}i" agent

# Include generic snippets of statements
IncludeOptional conf-enabled/*.conf

# Include the virtual host configurations:
IncludeOptional sites-enabled/*.conf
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