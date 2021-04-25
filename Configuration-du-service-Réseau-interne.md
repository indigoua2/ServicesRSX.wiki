# Configuration

## Etat de fonctionnement
Cette page parle des différentes fonctionnalités configurées (cfr [[étapes|https://github.com/indigoua2/ServicesRSX/wiki/Analyse-du-service-R%C3%A9seau-interne#etapes-de-configuration]]). 


### Fonctionnalités qui fonctionnent :

<details>
<summary>Voir plus</summary>

- [x] Installer Bind9

- [x] Implémenter Bind en tant que SOA interne (avec les différents fichiers de configurations et de zones)
   - [x] Modifier le fichier named.conf.options en précisant les instructions adéquates
   - [x] Créer le fichier de zone intranet.ephec-ti.be dans le répertoire master et y mettre les instructions adéquates
   - [x] Créer le fichier reverse 0.16.172.in-addr.arpa dans le répertoire master et y mettre les instructions adéquates
   - [x] Préciser les deux fichiers de zone créés dans le named.conf

- [x] Implémenter Bind en tant que résolveur
   - [x] Paramétrage de named.conf avec les zones (intranet.ephec-ti.be et 0.16.172.in-addr)

- [ ] Implémenter le site intranet

- [x] Modéliser un nombre représentatif de postes utilisateurs (via docker)

</details>

### Fonctionnalités qui ne fonctionnent pas :

<details>
<summary>Voir plus</summary>

- [x] **Fonctionnalité "résolveur" au 21-03-2021** : répond bien au "dig ns.intranet.ephec-ti.be" mais pas au "dig 172.168.0.2". <br>
**Pistes suivies** : Chercher des fautes de syntaxe dans les différents fichiers (de zones et de configuration du résolveur et du soa interne)

</details>


## Fichiers de configuration

### Organisation des fichiers

Les fichiers de configuration pour le service _Réseau interne_ sont organisés de la manière suivante : 
* Les fichiers de configuration du **_SOA-INTERNE_**, qui se trouvent dans le répertoire [SOA-INTERNE](https://github.com/indigoua2/ServicesRSX/tree/main/Services/SOA-INTERNE).
   1. Le fichier named.conf qui contient la configuration générale ainsi que les différentes zones correspondantes au *SOA INTERNE*.
   2. Un répertoire master qui contient les fichiers des zones (zone INTERNE et la zone REVERSE associée).

* Les fichiers de configuration du **_RESOLVER_**, qui se trouvent dans le répertoire [RESOLVER](https://github.com/indigoua2/ServicesRSX/tree/main/Services/RESOLVER).
   1. Le fichier named.conf qui contient la configuration générale du *RESOLVER*.

* Les fichiers de configuration de la **_DB_**, qui se trouvent dans le répertoire [[DB|https://github.com/indigoua2/ServicesRSX/tree/main/Services/INTERNE/DB]].
   1. Le fichier db.sql qui contient la configuration générale de la *DB*.

* Les fichiers de configuration de l'**_ERP_**, qui se trouvent dans le répertoire [[ERP|https://github.com/indigoua2/ServicesRSX/tree/main/Services/INTERNE/ERP]].
   1. Le fichier apache2.conf qui contient la configuration générale de apache.
   2. Le fichier intranet.conf qui contient la configuration générale de l'*ERP*.
   3. Le fichier index.php qui contient la page html dynamique de l'*ERP*.


### Fichiers pour le SOA-INTERNE

<details>
<summary>Voir plus</summary>

Le **_SOA-INTERNE_** se situe en zone interne. <br><br>
Il contient d'abord un premier fichier `named.conf`. Celui-ci contient un certain nombre de directives permettant de définir des options de configuration globales pour le serveur. Ce fichier permet également de déclarer les nouvelles zones pour lesquelles le serveur fait autorité. Il faut donc y ajouter/modifier les lignes suivantes ;


```shell	
options {
	#Le serveur écoute les requêtes depuis n'importe quelle interface en IPv6
	listen-on-v6 { any; };
	#Le serveur écoute les requêtes uniquement depuis les 2 interfaces précisées ci-dessous
	listen-on { 
		127.0.0.1;
		172.16.0.2;
	};

	#Le serveur refuse la récursion par raison de sécurité
	recursion no;
			
	#Autorise uniquement les requêtes depuis le réseau interne
	allow-query  {
		172.16.0.1;
		127.0.0.1;
	}; 
};

#Zone interne du réseau
zone "intranet.ephec-ti.be"{
	type master;
	#précise l'endroit où l'on peut retrouver le fichier de zone
	file "/etc/bind/master/intranet.ephec-ti.be";
};

#Zone reverse de la zone interne
zone "0.16.172.in-addr.arpa" {
	type master;
	#précise l'endroit où l'on peut retrouver le fichier de zone
	file "/etc/bind/master/0.16.172.in-addr.arpa";
};
        
```


### Fichiers de zones
Dans un premier temps, nous avons crée le fichier de zone `intranet.ephec-ti.be`.


```shell
$ORIGIN intranet.ephec-ti.be.
$TTL 86400
@               IN     SOA      ns.intranet.ephec-ti.be.     intranet.ephec.be. (
                                2001062501 # ; numéro qui permet au serveur de vérifier que le contenu du fichier est à jour
                                21600      # ; temps que le NS esclave doit attendre avant de demander au NS maître si il y a eu des changements dans la zone (ici après 6 heures) (6)
                                3600       # ; temps que le NS esclave doit attendre avant d'émettre une autre requête de rafraîchissement, au cas où le NS maître ne répondrait pas (ici après 1 heure) (6)
                                604800     # ; si le NS maître n'a pas répondu à une requête de rafraîchissement avant que la durée précisée (ici 1 semaine), le NS esclave ne répond plus en tant qu'autorité pour les requêtes lié à cet espace de nom (6)
                                86400 )    # ; demande que d'autres NS mettent en cache les informations pour cette zone pendant au moins la durée (ici 1 jour) (6)

@                IN     NS       ns.intranet.ephec-ti.be. # ; représente le serveur dns de la zone

resolv  IN      A               172.16.0.1
ns      IN      A               172.16.0.2
erp     IN      A               172.16.0.3 
db	IN      A	        172.16.0.4
``` 
([[6|http://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-rg-fr-4/s1-bind-zone.html]])

Ensuite, nous avons créé la zone reverse, appelée `0.16.172.in-addr.arpa`.

```shell
$ORIGIN 0.16.172.in-addr.arpa.
$TTL 86400
@               IN     SOA      ns.intranet.ephec-ti.be.     intranet.ephec.be. (
                                2001062501 # ; numéro qui permet au serveur de vérifier que le contenu du fichier est à jour
                                21600      # ; temps que le NS esclave doit attendre avant de demander au NS maître si il y a eu des changements dans la zone (ici après 6 heures) (1)
                                3600       # ; temps que le NS esclave doit attendre avant d'émettre une autre requête de rafraîchissement, au cas où le NS maître ne répondrait pas (ici après 1 heure) (1)
                                604800     # ; si le NS maître n'a pas répondu à une requête de rafraîchissement avant que la durée précisée (ici 1 semaine), le NS esclave ne répond plus en tant qu'autorité pour les requêtes lié à cet espace de nom (1)
                                86400 )    # ; demande que d'autres NS mettent en cache les informations pour cette zone pendant au moins la durée (ici 1 jour) (1)

@       IN     NS     	ns.intranet.ephec-ti.be. # ; représente le serveur dns de la zone

1		PTR		resolv.intranet.ephec-ti.be.
2		PTR		ns.intranet.ephec-ti.be.
3		PTR		erp.intranet.ephec-ti.be.
4		PTR		db.intranet.ephec-ti.be.
``` 
([[1|http://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-rg-fr-4/s1-bind-zone.html]])

</details>


### Fichiers pour le RESOLVER

<details>
<summary>Voir plus</summary>

Le **_RESOLVER_** se situe également en zone interne. <br><br>
Il ne contient qu'un seul fichier, nommé `named.conf`. Sa configuration est la suivante : 

Dans `named.conf`, DANS la section "options", il faut modifier les lignes suivantes :

```shell
	#adresses ip autorisées à envoyer des requêtes récursives
	allow-recursion {
		127.0.0.1/32;
		172.16.0.0/24;
		192.168.1.0/24;
		192.168.2.0/24;
		192.168.3.0/24;
		192.168.4.0/24;
		192.168.5.0/24;
	};

	#configure sur quelles adresses (IPv4 et IPv6) et port(s) écouter les requêtes
	listen-on { 
		127.0.0.1; 
		172.16.0.1; 
	}; 
	listen-on port 53 {any;};
	listen-on-v6 { none; };

```

Dans `named.conf`, APRES la section "options", il faut ajouter les lignes suivantes :

```shell
#Zone interne ==> Envoie requete au SOA
zone "intranet.ephec-ti.be" {
	type forward; #Type de dns
	forwarders {172.16.0.2;}; #Adresse à laquelle il transmet ses requêtes
	forward only; #Le serveur ne transfère que les requêtes DNS (2)
};

#Zone reverse ==> Envoie la requete inverse au SOA  
zone "0.16.172.in-addr.arpa" {                                                                  
        type forward;                                                                   
        forwarders {172.16.0.2;};                                                      
        forward only;                                                       
}; 
``` 
([[2|https://www.juniper.net/documentation/us/en/software/junos/security-policies/topics/ref/statement/forward-only-edit-system.html]])

</details>


### Fichiers pour la DB

<details>
<summary>Voir plus</summary>

La **_DB_** se place également en zone interne. <br><br>
Elle comporte un unique fichier `db.sql`, que nous avons créé. Celui-ci contient un certain nombre de directives permettant de définir des options de configuration globales pour la base de données, ainsi que les données contenues dans la DB.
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


### Fichiers pour le ERP

<details>
<summary>Voir plus</summary>

Le **_ERP_** se situe, tout comme les autres services ci-dessus, en zone interne. <br><br>
Elle contient d'abord un premier fichier `apache2.conf`. Il s'agit du principal fichier de configuration du serveur Apache. Il contient les directives de configuration qui donnent au serveur ses instructions. Il provient de cette [[page-ci|https://gist.github.com/Zeokat/3b5c1273a7da48e1ad94]]. 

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

Ensuite, nous avons créé le fichier  `intranet.conf`. Celui-ci permet de préciser différentes informations importantes.

```shell
#Permet le Virtual Hosting
<VirtualHost *:80> #Un hôte virtuel est créé pour chaque requête arrivant sur le port 80, toutes les ip arrivent sur le même site (* = toutes les adresses) (3)
    ServerAdmin c.sacre@students.ephec.be
    ServerName erp.intranet.ephec-ti.be

    Redirect permanent / https://erp.intranet.ephec-ti.be/ #Adresse vers laquelle sera redirigé le lien utilisé
    DocumentRoot /var/www/intranet #Répertoire à partir duquel les fichiers du site seront servis
    <Directory />
        Options FollowSymLinks 
        AllowOverride None # (4)
    </Directory>

    <Directory /var/www/intranet/>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride None
        Require all denied #d'abord refuser tout le monde, ensuite préciser les adresses qu'on accepte (ci_dessous)
        Require ip 172.16.0.0/24
        Require ip 192.168.3.0/24
        Require ip 192.168.4.0/24
        Require ip 192.168.5.0/24
        Require ip 192.168.1.0/24
        Require ip 192.168.2.0/24
    </Directory>

    #Préciser les fichiers de log des erreurs Apache (5)
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

    RewriteEngine on #Activer la redirection
    RewriteCond %{SERVER_NAME} =erp.intranet.ephec-ti.be #Créer une variable globale qui contient l'adresse de notre site (6)
    RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent] #Précise l'ancienne chaine de caractère qui sera substituée par la nouvelle chaine de caractère précisée également (6)
</VirtualHost>
```
([[3|https://stackoverflow.com/questions/51324958/what-is-the-meaning-of-star-in-virtualhost-80-in-apache]])
([[4|https://ma.ttias.be/avoid-allowoverride-all-in-apache-to-limit-disk-io-access/]])
([5](https://www.xmodulo.com/apache-error-log-location-linux.html))
([6](https://cwiki.apache.org/confluence/display/httpd/RewriteRule))
([7](https://cwiki.apache.org/confluence/display/HTTPD/RewriteCond))


Et pour finir, nous avons créé le fichier  `index.php`. Celui dernier représente la page qui sera renvoyée aux personnes qui veulent accéder au site intranet. Cette page html utilise le php pour aller chercher des données dans la base de données **_DB_** de la zone interne.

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
        <h1> ERP </h1>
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

</details>

<h6>Toutes les sources utiles à la compréhension et l'installation des différents éléments présents dans le service soa interne, résolveur, et site web intranet peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-R%C3%A9seau-interne#installation-bind9]].</h6>