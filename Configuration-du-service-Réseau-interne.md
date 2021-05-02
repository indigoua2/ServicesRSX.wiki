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
<summary>Voir plus</summary><br>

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
<summary>Voir plus</summary><br>

Le **_SOA-INTERNE_** se situe en zone interne. <br><br>
Il contient d'abord un premier fichier `named.conf`. Celui-ci contient un certain nombre de directives permettant de définir des options de configuration globales pour le serveur. Ce fichier permet également de déclarer les nouvelles zones pour lesquelles le serveur fait autorité. Il faut donc y ajouter/modifier les lignes suivantes ;


```php	
options {
	listen-on-v6 { any; }; #Le serveur écoute les requêtes depuis n'importe quelle interface en IPv6
	#Le serveur écoute les requêtes uniquement depuis les 2 interfaces précisées ci-dessous
	listen-on { 
		127.0.0.1;
		172.16.0.2;
	};

	recursion no; #Le serveur refuse la récursion par raison de sécurité
			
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

```arpa
$ORIGIN intranet.ephec-ti.be.
$TTL 86400
@               IN     SOA      ns.intranet.ephec-ti.be.     contact.l2-1.ephec-ti.be. (
                                2001062501 ; numéro qui permet au serveur de vérifier que le contenu du fichier est à jour
                                21600      ; temps que le NS esclave doit attendre avant de demander au NS maître si il y a eu des changements dans la zone (ici après 6 heures) (6)
                                3600       ; temps que le NS esclave doit attendre avant d'émettre une autre requête de rafraîchissement, au cas où le NS maître ne répondrait pas (ici après 1 heure) (6)
                                604800     ; si le NS maître n'a pas répondu à une requête de rafraîchissement avant que la durée précisée (ici 1 semaine), le NS esclave ne répond plus en tant qu'autorité pour les requêtes lié à cet espace de nom (6)
                                86400 )    ; demande que d'autres NS mettent en cache les informations pour cette zone pendant au moins la durée (ici 1 jour) (6)

@                IN     NS       ns.intranet.ephec-ti.be. ; représente le serveur dns de la zone

resolv  IN      A               172.16.0.1
ns      IN      A               172.16.0.2
erp     IN      A               172.16.0.3 
db	IN      A	        172.16.0.4
``` 
([[6|http://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-rg-fr-4/s1-bind-zone.html]])

Ensuite, nous avons créé la zone reverse, appelée `0.16.172.in-addr.arpa`.

```arpa
$ORIGIN 0.16.172.in-addr.arpa.
$TTL 86400
@               IN     SOA      ns.intranet.ephec-ti.be.     contact.l2-1.ephec-ti.be. (
                                2001062501 ; numéro qui permet au serveur de vérifier que le contenu du fichier est à jour
                                21600      ; temps que le NS esclave doit attendre avant de demander au NS maître si il y a eu des changements dans la zone (ici après 6 heures) (1)
                                3600       ; temps que le NS esclave doit attendre avant d'émettre une autre requête de rafraîchissement, au cas où le NS maître ne répondrait pas (ici après 1 heure) (1)
                                604800     ; si le NS maître n'a pas répondu à une requête de rafraîchissement avant que la durée précisée (ici 1 semaine), le NS esclave ne répond plus en tant qu'autorité pour les requêtes lié à cet espace de nom (1)
                                86400 )    ; demande que d'autres NS mettent en cache les informations pour cette zone pendant au moins la durée (ici 1 jour) (1)

@       IN     NS     	ns.intranet.ephec-ti.be. ; représente le serveur dns de la zone

1		PTR		resolv.intranet.ephec-ti.be.
2		PTR		ns.intranet.ephec-ti.be.
3		PTR		erp.intranet.ephec-ti.be.
4		PTR		db.intranet.ephec-ti.be.
``` 
([[1|http://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-rg-fr-4/s1-bind-zone.html]])

</details>


### Fichiers pour le RESOLVER

<details>
<summary>Voir plus</summary><br>

Le **_RESOLVER_** se situe également en zone interne. <br><br>
Il ne contient qu'un seul fichier, nommé `named.conf`. Sa configuration est la suivante : 

Dans `named.conf`, DANS la section "options", il faut modifier les lignes suivantes :

```php
# Adresses ip autorisées à envoyer des requêtes récursives
allow-recursion {
	127.0.0.1/32;
	172.16.0.0/24;
	192.168.1.0/24;
	192.168.2.0/24;
	192.168.3.0/24;
	192.168.4.0/24;
	192.168.5.0/24;
};

# Configure sur quelles adresses (IPv4 et IPv6) et port(s) écouter les requêtes
listen-on { 
	127.0.0.1; 
	172.16.0.1; 
}; 
listen-on port 53 {any;};
listen-on-v6 { none; };
```

Dans `named.conf`, APRES la section "options", il faut ajouter les lignes suivantes :

```php
# Zone interne ==> Envoie requete au SOA
zone "intranet.ephec-ti.be" {
	type forward; #Type de dns
	forwarders {172.16.0.2;}; #Adresse à laquelle il transmet ses requêtes
	forward only; #Le serveur ne transfère que les requêtes DNS (2)
};

# Zone reverse ==> Envoie la requete inverse au SOA  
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
<summary>Voir plus</summary><br>

La **_DB_** se place également en zone interne. <br><br>
Elle comporte un unique fichier `db.sql`, que nous avons créé. Celui-ci contient un certain nombre de directives permettant de définir des options de configuration globales pour la base de données, ainsi que les données contenues dans la DB.
Il faut donc y écrire les lignes suivantes ;


```sql
#Création des différents (5) utilisateurs qui pourront accéder à la DB (on ne voit ici que la structure utilisée, par soucis de sécurité on ne voit pas les informations confidentielles)
CREATE USER 'username'@'address' IDENTIFIED BY 'password';

#Création DB
CREATE DATABASE db_wt;

#Distribution des permissions à ces différents utilisateurs (seule la permission de lecture est accordée) (ce sont les mêmes adresses que précisées ci-dessus, mais encore une fois nous ne mettons que la strucure utilisée par soucis de sécurité)
GRANT SELECT ON db_wt.*  TO 'username'@'address';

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
<br>

Permissions accordées au niveau de la base de données :
* À l'utilisateur ```172.16.0.1```, seul le privilège SELECT a été accordé.
* À l'utilisateur ```localhost```, seul le privilège SELECT a été accordé.
* À l'utilisateur ```51.210.44.174```, seul le privilège SELECT a été accordé.
* À l'utilisateur ```172.16.0.3```, seul le privilège SELECT a été accordé.
* À l'utilisateur ```135.125.101.200```, les privilèges SELECT et INSERT ont été accordés, afin de pouvoir rajouter des informations via le formulaire du site.

</details>


### Fichiers pour le ERP

<details>
<summary>Voir plus</summary><br>

Le **_ERP_** se situe, tout comme les autres services ci-dessus, en zone interne. <br><br>
Elle contient d'abord un premier fichier `apache2.conf`. Il s'agit du principal fichier de configuration du serveur Apache. Il contient les directives de configuration qui donnent au serveur ses instructions. Il provient de cette [[page-ci|https://gist.github.com/Zeokat/3b5c1273a7da48e1ad94]]. 

```php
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

Ensuite, nous avons créé le fichier  `intranet.conf`. Celui-ci permet de préciser différentes informations importantes.

```php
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

```php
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