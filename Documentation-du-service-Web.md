# Documentation

## Guide de maintenance

Information importante : Pour le service WEB nous utilisons des VirtualHost !

> Apache divise ses fonctionnalités et ses composants en unités distinctes qui peuvent être configurées indépendamment. L'unité de base décrivant un site ou un domaine individuel s'appelle un virtualHost.

Les configurations se retrouvent dans [WEB](https://github.com/indigoua2/ServicesRSX/tree/main/Services/WEB).
Dans ce répertoire vous allez trouver plusieurs fichiers, d'abord pour le site "www.l2-1.ephec-ti.be"

* Le fichier `index.html` contenant la page statique
* Le fichier www.conf contenant les différentes directives pour le virtualHosting
* Le fichier `www-ssl.conf` qui sont les directives pour "avoir" la page en HTTPS.
   > Niveau sécurité, cette étape est indispensable

Puis, pour le site vitrine "b2b.l2-1.ephec-ti.be"
* Le fichier `index.php` contenant la page en dynamique et qui fait appel aux données se trouvant dans la DB
* Le fichier b2b.conf contenant les différentes directives pour le virtualHosting 
* Le fichier `b2b-ssl.conf` qui sont les directives pour "avoir" la page en HTTPS.
   > Niveau sécurité, cette étape est indispensable

### Configuration générale à respecter

#### Page statique

Pour la page `www.l2-1.ephec-ti.be`, nous avons, dans un premier temps, modifier le fichier `www.html` afin de lui ajouter les lignes suivantes : 

```shell
<html>
	<head>
	</head>
	<body>
		<h1> WWW site statique </h1>
	</body>
</html>
```

> Cette page est statique, elle ne fait pas appel à la DB.

Puis, la création d'un fichier `www.conf` est nécessaire afin de créer le nouveau virtual host. Il suffit de recopier les lignes suivantes dans ce nouveau fichier : 

```shell
<VirtualHost *:80>
	ServerAdmin c.sacre@students.ephec.be
        ServerName www.l2-1.ephec-ti.be
	DocumentRoot /var/www/
	

    <Directory /var/www/>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Order allow,deny
        allow from all
    </Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined



RewriteEngine on
RewriteCond %{SERVER_NAME} =www.l2-1.ephec-ti.be
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```

Mais, comme il est possible de voir sur ce fichier ci, il y a une ligne `Redirect permanent / https://www.l2-1.ephec-ti.be/`, cette ligne est indispensable pour le passage de HTTP vers HTTPS.

Pour le passage vers HTTPS, il est nécessaire créer un autre fichier nommé `www-ssl.conf`, mais avant cela, il faut créer un certificat 'auto-signé' comme suit : 

> openssl req -new -x509 -days 365 -nodes -out /etc/ssl/certs/mailserver.crt -keyout /etc/ssl/private/mailserver.key
Quelques commentaires par rapport à ce certificat
```
openssl : c'est l'outil de base de la ligne de commande pour créer et gérer les certificats, les clés et autres fichiers OpenSSL.
req : cette sous-commande spécifie que nous voulons utiliser la gestion des demandes de signature de certificats X.509 (CSR).
-nodes : indique à OpenSSL d'omettre l'option permettant de protéger notre certificat avec une phrase de passe. Nous avons besoin qu'Apache soit capable de lire le fichier, sans intervention de l'utilisateur, au démarrage du serveur. 
-days 365 : cette option définit la durée pendant laquelle le certificat sera considéré comme valide. 
-newkey rsa:2048 : spécifie que nous voulons générer un nouveau certificat et une nouvelle clé en même temps.
-keyout : cette ligne indique à OpenSSL où placer le fichier de clé privée que nous créons.
-out : indique à OpenSSL où placer le certificat que nous avons créé.

```
Ensuite, nous allons créer et modifier le fichier `www-ssl.conf`, le fichier d'hôte virtuel SSL pour notre site `www.l2-1.ephec-ti`. 

```shell
<IfModule mod_ssl.c>
        <VirtualHost _default_:443>
        ServerAdmin c.sacre@students.ephec.be
        ServerName www.l2-1.ephec-ti.be
        DocumentRoot /var/www/
        SSLEngine on
        SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
        SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
    <Directory /var/www/>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Order allow,deny
        allow from all
    </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        </VirtualHost>
</IfModule>
```

Voilà l'explication de quelques lignes dans ce fichier : 
```
SSLCertificateFile : Chemin du fichier CRT du certificat téléchargé précédemment
SSLCertificateKeyFile : Chemin vers la clé privée du certificat SSL de votre nom de domaine
```
Dans son état actuel, le serveur fournira à la fois un trafic HTTP non crypté et un trafic HTTPS crypté. Pour plus de sécurité, nous avons décidé de rediriger automatiquement le protocole HTTP vers le protocole HTTPS.
Pour ce faire, il suffit d'ajouter la ligne suivante dans le fichier `www.conf`: 
> Redirect permanent / https://www.l2-1.ephec-ti.be/

#### Page dynamique

Pour la page `b2b.l2-1.ephec-ti.be`, il suffit de réaliser les mêmes étapes que précédemment pour les fichier `b2b.conf` et `b2b-ssl.conf`. La caractéristique de cette page est qu'elle est DYNAMIQUE.

Dynamique veut simplement dire qu'elle fait appel à une DB.

Pour ce faire, nous avons créer un fichier `b2b.php` ayant les caractéristiques : 
```php
<?php
	$connexion = mysqli_connect('IPduVPS:3306', 'nomUtilisateur', 'motDePasse', 'nomDB') or die('Erreur de connexion');

?>
<html>
	<head>

	</head>
        <body>
                <h1> B2B </h1>
			<?php
			        $requete1 = mysqli_query($connexion,'SELECT * FROM jeux;');
				while($result = mysqli_fetch_row($requete1)) {
					 print '<div>Titre : '.$result[0].'. Prix : '.$result[1].'</div>';
				};

				 mysqli_close($connexion);

			?>
        </body>
</html>
```

Notre page réalise une connexion avec la DB et elle demande les informations depuis la table JEU. Cette connexion est réalisé à la deuxième ligne, elle nécessite l'adresse IP du VPS dans lequel se trouve la DB, le nom de l'utilisateur et son mot de passe.

Sinon, pour le reste des étapes, veuillez regarder les étapes de [Page Statique](https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-Web).


## Rajout / modification d'éléments pour ce service

Par exemple, pour ajouter le nouveau site web `www.exemple.ephec-ti.be`, il suffit de créer un premier fichier `index.html` contenant la page que vous souhaitez afficher. Par exemple : 
```html
<html>
   <head>
   </head>
   <body>
       <h1> Je suis la page EXEMPLE.</h1>
   </body>
</html>
```
Après cette étape, il suffit tout simplement de créer un virtualhost pour la page `www.exemple.ephec-ti.be`. Pour ce faire, il suffit d'ajouter ces éléments ci au fichier 
 `exemple.conf` :

```shell
<VirtualHost *:80>
	ServerAdmin c.sacre@students.ephec.be
        ServerName www.exemple.ephec-ti.be
	DocumentRoot /var/www/
	

    <Directory /var/www/>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Order allow,deny
        allow from all
    </Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined



RewriteEngine on
RewriteCond %{SERVER_NAME} =www.exemple.ephec-ti.be
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```
Cette étape, nous permet de créer ce site web mais il ne sera fonctionnel que en HTTP, ce qui veut dire que ce n'est pas du tout sécurisée.
Pour rendre ce site en HTTPS et donc, sécurisé, la création d'un fichier `exemple-ssl.conf` est nécessaire et d'ajouter les lignes suivantes : 

```shell
<IfModule mod_ssl.c>
        <VirtualHost _default_:443>
        ServerAdmin c.sacre@students.ephec.be
        ServerName www.exemple.ephec-ti.be
        DocumentRoot /var/www/
        SSLEngine on
        SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
        SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
    <Directory /var/www/>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Order allow,deny
        allow from all
    </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        </VirtualHost>
</IfModule>
```
La finition de cette étape permettera de rendre notre site exemple.ephec-ti.be plus sécurisé puisqu'il sera en HTTPS.

> Il est imperative d'ajouter l'adresse IP du serveur dans lequel est hébergé ce site site dans le fichier de zone correspondant (Voir SOA-EXTERNE) 

Une fois ceci est fait, il suffit de relancer le service et automatiquement vous devriez avoir accès au site.

## Mise à jour de APACHE2

Pour voir l'état de APACHE2, il suffit de faire : 

```shell
$ sudo systemctl status apache2
* apache2.service - The Apache HTTP Server
     Loaded: loaded (/lib/systemd/system/apache2.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2021-04-23 22:36:30 UTC; 1h ago
       Docs: https://httpd.apache.org/docs/2.4/
   Main PID: 29435 (apache2)
      Tasks: 55 (limit: 1137)
     Memory: 8.0M
     CGroup: /system.slice/apache2.service
             ├─29435 /usr/sbin/apache2 -k start
             ├─29437 /usr/sbin/apache2 -k start
             └─29438 /usr/sbin/apache2 -k start
```

Si vous voulez le mettre à jour : 

```shell
$ sudo apt-get update && sudo apt-get upgrade
$ sudo apt install apache2
```


## Troubleshooting

**COMMANDES**

1. Utilisation de la commande `dig`.
   > Permet de faire des requêtes DNS à un résolveur DNS.
2. Utilisation de la commande `elinks`
   > Permet de 'lancer' notre page depuis la ligne de commande
3. Utilisation de la commande `curl`
   > Permet de vérifier la connectivité aux URLs
4. Utilisation de l'outil [MX Toolbox](http://mxtoolbox.com)
   > Permet de vérifier le bon fonctionnement des page HTTPS.


**VERIFICATION DE LA SYNTAXE DES FICHIERS**

#### 1. Afin de vérifier la syntaxe des fichiers
```shell
apache2# apachectl configtest
``` 

#### 2. Afin de relancer le serveur apache2
```shell
apache2# systemctl reload apache2
``` 


**CONSULTATION DES LOGS**

En cas de dysfonctionnement, n'hésitez pas à consulter le fichier `error.log` et le fichier `access.log` se trouvant tout les deux dans le répertoire `var/log/apache2/`.

`error.log`
> C'est l'endroit où Apache envoie des informations de diagnostic et enregistre les erreurs qu'il rencontre lors du traitement des demandes. C'est le premier endroit à consulter lorsqu'un problème survient au démarrage du serveur ou dans son fonctionnement, car il contient souvent des détails sur ce qui n'a pas fonctionné et sur la façon de le résoudre.

`access.log`
> Les access.log d'Apache stockent des informations sur les événements qui se sont produits sur votre serveur web Apache. Par exemple, lorsqu'une personne visite votre site web, un log est enregistré et stocké pour fournir à l'administrateur du serveur web Apache des informations telles que l'adresse IP du visiteur, les pages qu'il a consultées, les codes d'état, le navigateur utilisé, etc...

### ERREURS FRÉQUENTES

Plusieurs erreurs peuvent provoquer que notre service WEB ne marche pas / plus, voici une liste non-exhaustive.

<details>

1. En utilisant un firewall et qu'il est mal configuré, il peut bloqué les ports 80 et 443. 
    > Une bonne configuration du firewall est requise.
2. Mauvaise configuration des fichiers de configuration pour les pages
    > Lisez attentivement la section 'Troubleshooting'
3. Ne pas avoir le bon certificat et donc, pas en HTTPS
    > Impérative de changer cela pour la sécurité
</details>