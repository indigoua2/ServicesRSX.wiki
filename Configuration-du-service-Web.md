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
* Les fichiers de configuration du **_WEB_** se retrouvent dans le répertoire **_WEB_**.
   1. Le fichier [[apache2.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/apache2.conf]] contient la configuration générale de apache.
   2. Le fichier [[b2b.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/b2b.conf]] contient la configuration générale pour le site de *B2B*.
   3. Le fichier [[b2b.php|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/b2b.php]] contient le code html du site *B2B* ainsi que le php afin de rendre le html dynamique.
   4. Le fichier [[www.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www.conf]] contient la configuration générale pour le site de *WWW*.
   5. Le fichier [[www.html|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www.html]] contient le code du site *WWW*.
   6. Le fichier [[www-ssl.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www-ssl.conf]] contient la configuration générale pour rendre le site *WWW* accessible en https.


### Fichiers pour le WEB

<details>
<summary>Voir plus</summary>

Le **_WEB_** contient d'abord un premier fichier `apache2.conf`. Celui-ci contient un certain nombre de directives permettant de définir le service apache. Aucune information n'y a été modifiée.


Ensuite, le second fichier qu'on y retrouve est le `b2b.conf`. Ce dernier permet de définir le site web *b2b.ephec-ti.be*.

```shell	
<VirtualHost *:80> #Un hôte virtuel est créé pour chaque requête arrivant sur le port 80, toutes les ip arrivent sur le même site (* = toutes les adresses) (1)
	ServerAdmin c.sacre@students.ephec.be
	ServerName b2b.l2-1.ephec-ti.be
	DocumentRoot /var/www/b2b/ #Repertoire à partir duquel les fichiers du site seront servise

	<Directory /var/www/b2b/>
		Options -Indexes +FollowSymLinks 
		AllowOverride all #permet de passer outre certains paramètres Apache via .htaccess (2)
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

Un autre fichier qu'on y retrouve est le `b2b.php`. Ce dernier est une page HTML qui sera renvoyée lorsque les utilisateurs joindront le site *b2b.ephec-ti.be*. Le HTML contient du PHP afin de pouvoir aller chercher dynamiquement des données dans la base de données dans la zone interne et d'afficher celles-ci.

```shell	
<?php
    $connexion = mysqli_connect('51.210.44.174:3306', 'wtl2-1', 'vps-ikram', 'db_wt') or die('Erreur de connexion');
    #Précise l'ip sur laquelle aller chercher la DB, le nom de l'utilisateur qui possède des permissions ainsi que son mot de passe, et le nom de la DB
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

On retrouve également le fichier `www.conf`. Ce dernier permet de définir des instructions à propos du site *www.ephec-ti.be*.

```shell
<VirtualHost *:80> #Un hôte virtuel est créé pour chaque requête arrivant sur le port 80, toutes les ip arrivent sur le même site (* = toutes les adresses) (1)
	ServerAdmin c.sacre@students.ephec.be
	ServerName www.l2-1.ephec-ti.be
	DocumentRoot /var/www/ #Repertoire à partir duquel les fichiers du site seront servis
	Redirect permanent / https://www.l2-1.ephec-ti.be/ #Adresse vers laquelle sera redirigé le lien utilisé

	<Directory /var/www/>
		Options -Indexes +FollowSymLinks 
		AllowOverride all #permet de passer outre certains paramètres Apache via .htaccess (2)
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

Et pour finir, le dernier fichier qu'on retrouve est le `www-ssl.conf`. Ce dernier contient des instructions utiles à l'implémentation de l'https.

```shell	
#IfModules permet de produire une configuration basée sur des conditions (est ce que le module mod_ssl est chargé par Apache httpd, si oui alors on exécute) (7)
<IfModule mod_ssl.c> #mode_ssl.c = Cryptographie forte utilisant les protocoles Secure Sockets Layer (SSL) et Transport Layer Security (TLS). (8)
	<VirtualHost _default_:443> #en https cette fois / _default_ pour attraper les requêtes à destination d'une adresse non spécifiée (9)
			ServerAdmin c.sacre@students.ephec.be
			ServerName www.l2-1.ephec-ti.be
			DocumentRoot /var/www/ #Repertoire à partir duquel les fichiers du site seront servis

			#Options SSL nécessaires pour faire pointer Apache vers notre certificat et notre clé (10)
			SSLEngine on
			SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
			SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key

			<Directory /var/www/>
					Options -Indexes +FollowSymLinks 
					AllowOverride all #permet de passer outre certains paramètres Apache via .htaccess (2)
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

<h6>Toutes les sources utiles à la compréhension et l'installation des différents éléments présents dans le service web peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-Web]].</h6>
