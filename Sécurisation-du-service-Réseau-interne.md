# Analyse de sécurité

## Identification des risques pour le service DNS INTERNE et ERP (WEB)

#### Risque pour le DNS **INTERNE** 

Les attaques de type **'Man in the Middle'**. Dans ces types d'attaques, les pirates manipulent les entrées du cache d'un serveur DNS afin de les persuader de répondre aux demandes avec de fausses adresses de destination. 
 
Le **DNS ID spoofing** consiste à récupérer le numéro d’identification d’une requête DNS soit en écoutant le réseau ou en utilisant une faille sur le serveur permettant la prédiction de ce numéro. Avec ce numéro, l’usurpateur va répondre à la requête du client DNS en faussant la réponse. Cela causera le fait que le client utilisera l’IP du pirate.

  > Ursupation DNS **INTERNE** 

Le **déni de service** consiste à inonder le serveur de requêtes afin de le rendre inefficace. En d'autres mots, il surcharge le serveur l'empêchant de répondre aux requêtes et, de ce fait, les utilisateurs ne pourront l'utiliser. 
 
   > Une attaque DDoS réussie contre un serveur DNS peut provoquer une panne, ce qui rend les utilisateurs incapables de naviguer sur le Web (entre autres).

Le **cache poisoning** est le fait de faire croire à un serveur DNS qu’il reçoit une réponse valide à une requête qu’il effectue, alors qu’elle est frauduleuse. Cette attaque permet notamment la redirection d’un utilisateur vers un faux site ou une application malveillante.[*](https://www.futura-sciences.com/tech/definitions/informatique-cache-poisoning-2103/)


#### Risque pour le site web

**L'injection SQL** est une vulnérabilité qui permet à l'attaquant d'envoyer ou d'"injecter" des instructions SQL de manière malveillante et malencontreuse dans le code SQL programmé pour la manipulation de la base de données, ce qui mettrait en danger toutes les données stockées. L'objectif de cette attaque est de pouvoir modifier le comportement de nos requêtes par le biais de paramètres indésirables, ce qui permet de falsifier des identités, d'obtenir et de divulguer des informations de la base de données.

Le **CROSS-SITE SCRIPTING** (XSS). L'objectif est d'injecter du contenu dans une page qui corrompt le navigateur de la cible. Le pirate peut ainsi modifier la page web selon ses envies, voler des informations sur les cookies, récupérer des données sensibles ou y injecter un code malveillant dans le but, par exemple, de contrôler l’ordinateur de sa victime à distance. ([[8|https://www.pandasecurity.com/fr/mediacenter/malware/attaques-informatiques-courantes/]]) Le concept est donc d'inciter une application à envoyer un script malveillant par le biais du navigateur, qui croit que ce script provient d'un site web de confiance. Chaque fois qu'un utilisateur final accède à la page concernée, son navigateur télécharge et exécute le script malveillant comme s'il faisait partie de la page. Dans la majorité des attaques XSS, l'attaquant tente de détourner la session de l'utilisateur en volant ses cookies et ses jetons de session, ou profite de l'occasion pour diffuser des logiciels malveillants et des scripts malveillants. ([[9|https://www.checkmarx.com/blog/3-ways-prevent-xss/]])

> Ces vulnérabilités se trouvent sur le serveur, mais sont destinées à attaquer le client.

> En général, il est nécessaire que le client suive un lien dans l'application, dans lequel un paramètre a été modifié, pour permettre l'ajout de code, qui sera exécuté dans le navigateur du client.

Lors de la navigation sur des pages **HTTP**, toutes les informations échangées entre notre appareil et le serveur du site peuvent être interceptées. Cela signifie que lors de la saisie de noms d'utilisateur, de mots de passe ou du remplissage de formulaires, par exemple, toutes ces données peuvent être compromises.

Une page HTTP ne chiffre pas le contenu. Tout ce qui est envoyé est exposé à l'interception par des intrus disposant des connaissances nécessaires. Logiquement, cela affecte notre vie privée et notre sécurité.

L'usurpation d’identité numérique, appelée **CYBERSQUAT** ([[6|https://www.generali.fr/entreprise/risque-numerique-fiches-pratiques/6-securite-site-web/]]) est l'enregistrement, le trafic ou l'utilisation d'un nom de domaine Internet avec l'intention de mauvaise foi de profiter de l'achalandage d'une marque appartenant à quelqu'un d'autre. Le cybersquatteur propose ensuite de vendre le domaine à la personne ou à la société propriétaire d'une marque commerciale contenue dans le nom à un prix exagéré. ([[7|https://en.wikipedia.org/wiki/Cybersquatting]])

L'attaque **DDOS**, ou Déni de services est également un attaque que l'on peut retrouver à l'encontre des sites web. Le but de cette attaque est de rendre indisponible un service web en le surchargeant, soit en saturant sa bande passante, soit en épuisant ses ressources en lançant un très grand nombre de sessions, de requêtes, de traitements … Le site pourrait également servir de serveur de rebond pour attaquer la véritable cible, le site sera alors également impacté. 
Les attaques peuvent être effectuées de plusieurs manières différentes. Les botnets, qui sont de vastes réseaux d'ordinateurs, sont souvent utilisés pour mener des attaques DDoS. Ils sont généralement composés d'ordinateurs compromis (par exemple, des IoT, des serveurs, des stations de travail, des routeurs, ...) qui sont contrôlés par un serveur central. Les attaques DDoS peuvent également provenir de dizaines de milliers d'ordinateurs en réseau qui ne sont pas compromis. Au contraire, ils sont mal configurés ou simplement incités à participer à un botnet, alors qu'ils fonctionnent normalement. 

## Contre-mesures possibles pour sécuriser les services

Afin d'empêcher un pirate d'obtenir des informations sur notre version de Bind et en connaître les failles, il est nécessaire de masquer celle-ci.

Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones.

Afin d'éviter le cache poisoning, l'utilisation de **DNSSEC** est nécessaire. Ce service va sécuriser l'authenticité des réponses DNS. Lorsque le navigateur envoie une requête, celle-ci revient avec une clef d'authentification qui atteste que l'IP renvoyée est la bonne. C'est une signature cryptographique des enregistrement DNS.[*](https://www.ovh.com/fr/domaines/service_dnssec.xml) L'utilisateur aura alors la certitude qu'il accède au bon site lorsqu'il reçoit une IP validée par DNSSEC.

## Justification et contre-mesures mises
#### Pour DNS INTERNE
Avant tout et pour éviter des grands risques, nous avons décidé de séparer la répartition des serveurs en deux zones. Une zone **INTERNE** contenant tous les services qui ne doivent être accessible que depuis "l'intérieur" et cela nous permet de paramétrer des restrictions/autorisations des requêtes. Ceci nous évitera d'avoir des requêtes de n'importe quel client venant de n'importe quel réseau. 

   > La différenciation du DNS Interne et Externe est indispensable !

La sécurisation de ce service passera aussi par l'utilisation de `DNSSec`, qui est une signature électronique qui authentifie la source des réponses.
   > Prévention du cache poisoning

Afin d'empêcher un pirate d'obtenir des informations sur notre version de Bind et en connaître les failles, il est nécessaire de masquer celle-ci.

Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones.

D'abord, pour sécuriser notre DNS INTERNE, il est nécessaire d'utiliser la dernière version de BIND.

De plus et comme indiqué dans les [Contre-mesures possibles](#contre-mesures), il est nécessaire de mettre en place `DNSSec` nous permettant ainsi de pouvoir gérer la protection des données et des enregistrements DNS. Il sera donc indispensable d'activer `dnssec-validation` qui permet de signer les paquets afin d'éviter l'usurpation d'identité.

Nous avons mis en place l'autorisation des requêtes venant d'une liste de réseaux/sous-réseaux afin de n'accepter que les requêtes propres à la zone interne. Nous avons modifié le fichier **named.conf.options** en ajoutant: 
``` 
allow-query {
		127.0.0.1;
		172.16.0.0/24;
		192.168.1.0/24;
		192.168.2.0/24;
		192.168.3.0/24;
		192.168.4.0/24;
		192.168.5.0/24;
};
``` 
Nous avons également choisi de cacher la version de Bind afin d'empêcher les éventuels pirates à trouver les failles. Pour connaître la version de Bind, il faut utiliser la commande ```named -v```. Il suffira de modifier également le fichier **named.conf.options** avec la commande : 
```
version "Inconnu";
```
 
 
Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones. On modifie également le fichier **named.conf.options** :_
``` 
allow-transfer { none; };
```

Comme indiqué plus haut, l'utilisation de DNSSEC est nécessaire afin d'empêcher le cache poisoning et de protéger les données DNS. Nous retrouvons donc dans le fichier named.conf la mise en place de DNSSEC avec les lignes, il faut savoir que le paramètre auto fait que DNSsec utilisera les clés intégrées de Bind :

```
dnssec-enable yes;
dnssec-validation auto;
```

#### Pour la page ERP

Plusieurs éléments ont été mis en place afin d'assurer la sécurité de notre service web. Cela va de scripts complets implémentés à de simples instructions placées dans les fichiers de configuration.

<details>
<summary>&emsp; HTTPS</summary><br>

L'utilisateur que nous utilisons pour nous connecter à la base de données à partir de notre code doit avoir les bons privilèges pour effectuer les actions dont nous avons besoin. N'utilisez jamais un utilisateur root ayant accès à toutes les bases de données, car cela faciliterait l'accès des pirates à toutes les informations.

L'étape la plus importante afin de sécuriser notre site web en interne est de notre mettre en place l'HTTPS.
Pour ce faire, nous avons utilisé le module mode_ssl.c, qui permet une cryptographie forte utilisant les protocoles Secure Sockets Layer (SSL) et Transport Layer Security (TLS). Ce module assure la prise en charge de SSL v3 et TLS v1.x pour le serveur HTTP Apache. Il s'appuie sur OpenSSL pour fournir le moteur de cryptographie.([[18|https://httpd.apache.org/docs/current/mod/mod_ssl.html]])

Tout premièrement, un contrat SSL est généré grâce à blabla.

Ensuite, nous avons écrit les instructions permettant de préciser le chemin du contrat SSL généré ci_dessus :
```shell
SSLEngine on
SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
```

(Instruction que l'on peut retrouver dans le fichier www.ssl.conf (mettre le path))

Et pour finir, il est nécessaire de préciser dans le fichier www.conf que la redirection est activée, ainsi que l'adresse vers laquelle les utilisateurs seront redirigés :

```shell
Redirect permanent / https://www.l2-1.ephec-ti.be/ #Adresse vers laquelle sera redirigé le lien utilisé
	
RewriteEngine on #On active la redirection
RewriteCond %{SERVER_NAME} =www.l2-1.ephec-ti.be #Créer une variable globale qui contient l'adresse de notre site (19)
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent] #Précise l'ancienne chaine de caractère qui sera substituée par la nouvelle chaine de caractère précisée également (19)
```
([19](https://cwiki.apache.org/confluence/display/httpd/RewriteRule))

</details>


<details>
<summary>&emsp; Accès sur les fichiers / dossiers</summary>

#### Dans un premier temps :
Dans les fichiers de configuration apache2.conf ([[web|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/apache2.conf]] et [[intranet|https://github.com/indigoua2/ServicesRSX/blob/main/Services/INTERNE/ERP/apache2.conf]]), nous retrouvons les instructions suivantes : 
```shell
<FilesMatch "^\.ht">
        Require all denied
</FilesMatch>
```
Celles-ci permettent d'éviter que les fichiers _.htaccess_ et _.htpasswd_ ne soient visualisés par les clients Web.


Le fichier **_.htaccess_** est un simple fichier texte qui est utilisé pour configurer les serveurs web. Ce fichier permet de contrôler l'accès aux fichiers et aux dossiers.
Lorsqu'un serveur web comme Apache détecte un fichier htaccess, il l'exécute et donne accès aux fichiers et aux dossiers selon les règles énoncées dans ce fichier. 
Le fichier '.htaccess' peut sembler très banal mais il contrôle certains des aspects les plus importants d'un site web (notamment les redirections, les contrôles d'accès, la réécriture d'URL, etc.).
Si ce fichier est absent ou mal configuré, les attaquants peuvent causer beaucoup de dégâts à votre site Web (ex. : rediriger les visiteurs vers des sites web malveillants ou des logiciels malveillants, rediriger les utilisateurs sur des pages d'erreur vers des sites nuisibles, ajouter des logiciels malveillants à votre site Web, accéder à des fichiers, s'ils ne sont pas protégés, Voler la bande passante de votre serveur, Lister tous les fichiers importants, tenter des attaques par injection SQL en utilisant des caractères spéciaux, ...). ([[21|https://www.getastra.com/blog/cms/htaccess-is-important/]])

**_.htpasswd_**, quant à lui, est un fat-file (= base de données stockée dans un fichier ([[22|https://en.wikipedia.org/wiki/Flat-file_database]])) utilisé pour stocker les noms d'utilisateur et les mots de passe pour l'authentification de base sur un serveur HTTP Apache. Ce fichier est constitué de lignes, où chaque ligne correspondant à un nom d'utilisateur, suivi d'un deux-points, suivi d'une chaîne contenant le mot de passe haché éventuellement précédé d'un spécificateur d'algorithme ("$2y$", "$apr1$" ou "{SHA}") et/ou d'un sel. ([[23|https://en.wikipedia.org/wiki/.htpasswd]])


Il est dès lors important de limiter l'accès à ces fichiers sensibles et puissants, et les instruction précisées ci-dessus nous aide à atteindre cet objectif.

***

#### Dans un second temps : 

De plus, toujours dans les fichiers de configuration apache2.conf ([[web|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/apache2.conf]] et [[intranet|https://github.com/indigoua2/ServicesRSX/blob/main/Services/INTERNE/ERP/apache2.conf]]), dans le modèle de sécurité par défaut du serveur Apache2 HTTPD, nous n'autorisons pas l'accès au système de fichiers racine en dehors de /usr/share et /var/www ;
```shell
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
```

Cela limite donc, une fois de plus, les accès aux différents fichiers / dossiers.

</details>

<details>
<summary>&emsp; Permissions DB</summary><br>

Au niveau de la base de données, l'instruction suivante a été mise en place :
```shell
GRANT SELECT ON db_wt.* TO 'username'@'address';
```

Elle permet d'attribuer les permissions aux différents utilisateurs. Dans notre cas, la lecture est la seule permission donnée. Cela permet, d'une part,  d'éviter que des données soient insérées dans la base de données par qui que ce soit. Et de plus, les utilisateurs ne font que lire les données de la base de données, une permission minimale est donc adéquate et suffisante.

Une autre solution de sécurité pour la base de données est la mise en place de mots de passe forts. Pour l'instant, ils restent assez simples, afin de faciliter l'implémentation, mais il est prévu de mettre en place des mots de passe forts, et différents pour chaque utilisateur.

</details>


> Une bonne configuration du firewall est requise, pour voir plus d'information concernant le firewall :  [UFW et Fail2ban](https://github.com/indigoua2/ServicesRSX/wiki/S%C3%A9curisation-du-prototype)
