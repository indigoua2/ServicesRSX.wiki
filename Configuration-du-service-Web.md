# Configuration

## Etat de fonctionnement
Cette page parle des différentes fonctionnalités configurées (cfr [[étapes|https://github.com/indigoua2/ServicesRSX/wiki/Analyse-du-service-Web#etapes-de-configuration]]). 


### Fonctionnalités qui fonctionnent :

<details>
<summary>Voir plus</summary>

- [x] Installer Apache avec php5 (module PHP), php5-dev (fichiers de développements nécessaires pour certains modules), php5-gd (librairie GD, pour manipuler les images) et apache2-utils (quelques utilitaires)[*](http://fabienveyrat.fr/serveur/configurer-serveur-web-debian/)

- [ ] Configurer Apache :
  - [ ] Adresses et ports
  - [ ] Sécurité
  - [x] Virtual hosts

- [ ] Installer et configurer le serveur SFTP (transfert de fichiers sécurisé)[*](https://memo-linux.com/mettre-en-place-un-serveur-sftp-sous-debian-8/)

- [x] Installer et configurer le serveur MySQL
  - [ ] Sécuriser l'installation :
    - [x] Enlever l'accès anonyme
    - [ ] Empêcher l'accès root depuis un autre ordinateur
    - [x] Supprimer la base de donnée de test et son accès
    - [x] Changer le mot de passe

- [ ] Installer et configurer PhpMyAdmin (permet la création d'utilisateurs avec privilèges sur la base de données)[*](http://sdz.tdct.org/sdz/apprenez-a-installer-un-serveur-web-sous-debian.html)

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
<VirtualHost *:80>
	ServerAdmin c.sacre@students.ephec.be
        ServerName b2b.l2-1.ephec-ti.be
	DocumentRoot /var/www/b2b/ #Précision du dossier contenant les fichiers utiles à l'affichage du site

	<Directory /var/www/b2b/>
		Options -Indexes +FollowSymLinks
		AllowOverride all
		Order allow,deny
		allow from all
	</Directory>

	#Préciser les fichiers de log des erreurs Apache
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```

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
                #requete1 contient la reponse à la requête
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
<VirtualHost *:80>
	ServerAdmin c.sacre@students.ephec.be
        ServerName www.l2-1.ephec-ti.be
	DocumentRoot /var/www/ #Précision du dossier contenant les fichiers utiles à l'affichage du site
	Redirect permanent / https://www.l2-1.ephec-ti.be/ #Adresse vers laquelle sera redirigé le lien utilisé

    <Directory /var/www/>
        Options -Indexes +FollowSymLinks #active l'option précisée, qui signifie que le serveur suivra tout lien symbolique (1)
        AllowOverride all 
        Order allow,deny
        allow from all
    </Directory>

	#Préciser les fichiers de log des erreurs Apache (2)
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

	RewriteEngine on #On active la redirection
	RewriteCond %{SERVER_NAME} =www.l2-1.ephec-ti.be #Créer une variable globale qui contient l'adresse de notre site (3)
	RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent] #Précise l'ancienne chaine de caractère qui sera substituée par la nouvelle chaine de caractère précisée également (4)
</VirtualHost>
```
([1](https://www.cl.cam.ac.uk/~jw35/courses/apache/html/c791.htm))
([2](https://www.xmodulo.com/apache-error-log-location-linux.html))
([3](https://cwiki.apache.org/confluence/display/HTTPD/RewriteCond))
([4](https://cwiki.apache.org/confluence/display/httpd/RewriteRule))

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
<IfModule mod_ssl.c>
        <VirtualHost _default_:443>
                ServerAdmin c.sacre@students.ephec.be
                ServerName www.l2-1.ephec-ti.be
                DocumentRoot /var/www/ #Repertoire à partir duquel les fichiers seront services

                ErrorLog ${APACHE_LOG_DIR}/error.log
                CustomLog ${APACHE_LOG_DIR}/access.log combined

                #Options SSL nécessaires pour faire pointer Apache vers notre certificat et notre clé (1)
                SSLEngine on
                SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
                SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key

                <Directory /var/www/>
                        Options -Indexes +FollowSymLinks
                        AllowOverride all
                        Order allow,deny
                        allow from all
                </Directory>

                ErrorLog ${APACHE_LOG_DIR}/error.log
                CustomLog ${APACHE_LOG_DIR}/access.log combined
        </VirtualHost>
</IfModule>
```
([[1|https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-20-04-fr]])

</details>

<h6>Toutes les sources utiles à la compréhension et l'installation des différents éléments présents dans le service web peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-Web]].</h6>
