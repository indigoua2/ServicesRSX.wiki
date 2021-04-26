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

#### Pour DNS
Afin d'empêcher un pirate d'obtenir des informations sur notre version de Bind et en connaître les failles, il est nécessaire de masquer celle-ci.

Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones.

Afin d'éviter le cache poisoning, l'utilisation de **DNSSEC** est nécessaire. Ce service va sécuriser l'authenticité des réponses DNS. Lorsque le navigateur envoie une requête, celle-ci revient avec une clef d'authentification qui atteste que l'IP renvoyée est la bonne. C'est une signature cryptographique des enregistrement DNS.[*](https://www.ovh.com/fr/domaines/service_dnssec.xml) L'utilisateur aura alors la certitude qu'il accède au bon site lorsqu'il reçoit une IP validée par DNSSEC.


#### Pour ERP

##### Contre-mesure Injection SQL

> Il est très important de pouvoir prévenir ce type d'attaques. L'atténuation des attaques par injection SQL n'est pas très difficile à atteindre, contrairement à d'autres types d'attaques. Voici une liste de solutions / conseils applicables :

<pre>

1. Une première solution serait d'implémenter un pare-feu d'application Web (WAF). Ce dernier peut détecter et bloquer les attaques par injection SQL de base. ([[2|https://www.csoonline.com/article/3257429/what-is-sql-injection-how-these-attacks-work-and-how-to-prevent-them.html]])
2. On peut aussi mettre en place des systèmes de détection d'intrusion (IDS). Qu'ils soient basés sur le réseau ou sur l'hôte, ils peuvent être réglés pour détecter les attaques par injection SQL. Les IDS basés sur le réseau peuvent surveiller toutes les connexions au serveur de base de données et signaler toute activité suspecte. Un IDS basé sur l'hôte peut surveiller les journaux du serveur Web et alerter lorsque quelque chose d'étrange se produit. ([[2|https://www.csoonline.com/article/3257429/what-is-sql-injection-how-these-attacks-work-and-how-to-prevent-them.html]])
3. C'est également important de nettoyer les entrées de la base de données. Toute entrée dans la base de données de l'application Web doit être considérée comme indigne de confiance et traitée en conséquence. ([[2|https://www.csoonline.com/article/3257429/what-is-sql-injection-how-these-attacks-work-and-how-to-prevent-them.html]])
4. De plus, il est primordial de limiter les privilèges des comptes. De donner à l'application web les privilèges minimums dont elle a besoin pour fonctionner. ([[2|https://www.csoonline.com/article/3257429/what-is-sql-injection-how-these-attacks-work-and-how-to-prevent-them.html]]) Si un site Wev n'a besoin que d'extraire du contenu web d'une base de données à l'aide de l'instruction SELEC, il est inutile de donner aux identifiants de connexion à la base de données du site Web d'autres privilèges comme les privilèges INSERT, UPDATE ou DELETE. Dans de nombreux cas, ces privilèges peuvent être gérés à l'aide de rôles de base de données appropriés pour les comptes.  Ne surtout pas permettre à l'application Web de se connecter à la base de données avec des privilèges d'administrateur. ([[10|https://security.berkeley.edu/education-awareness/how-protect-against-sql-injection-attacks]])
5. Bien sur, il va de soi qu'il faut maintenir  à jour tous les composants logiciels des applications Web, que ce soit les bibliothèques, les plug-ins, les frameworks, les logiciels de serveur Web ou encore de serveur de base de données, avec les derniers correctifs de sécurité disponibles auprès des fournisseurs. ([[10|https://security.berkeley.edu/education-awareness/how-protect-against-sql-injection-attacks]])
6. Il est également judicieux d'éviter d'utiliser des comptes de base de données partagés entre différents sites ou applications Web. 
7. Pour finir, un dernier conseil serait de configurer des rapports et des traitements d'erreurs appropriés sur le serveur web et dans le code, afin que les messages d'erreur de la base de données ne soient jamais envoyés au navigateur web du client. Les attaquants peuvent exploiter les détails techniques des messages d'erreur verbeux pour ajuster leurs requêtes en vue d'une exploitation réussie. ([[10|https://security.berkeley.edu/education-awareness/how-protect-against-sql-injection-attacks]])

</pre>


##### Contre-mesure DDoS

> Voici une liste de choses à faire pour prévenir ce type d'attaque : 
<pre>

1. La première chose à faire, pour atteindre une atténuation des DDoS, serait de définir les conditions normales du trafic réseau en identifiant les "modèles de trafic" qui sont importants pour l'identification et l'alerte des menaces. L'atténuation des attaques DDoS implique également de distinguer le trafic entrant pour séparer le trafic humain des bots de type humain et des navigateurs Web piratés. Cette méthode est réalisée en comparant les signatures et en analysant divers attributs du trafic, notamment les adresses IP, les variantes de cookies, les en-têtes HTTP et les empreintes JavaScript. ([[11|https://www.blockdos.net/what-is-ddos-protection-secure-ddos-attacks/]]) Lorsque le DDoS frappe, il n'y a pas de temps pour réfléchir aux meilleures mesures à prendre. Celles-ci doivent être définies à l'avance, pour permettre des réactions rapides et éviter tout impact (faire donc, au préalable, une liste de contrôle des systèmes par exemple. Ou encore former une équipe d'intervention, féfinir les procédures de notification et d'escalade, inclure la liste des contacts internes et externes qui doivent être informés de l'attaque, ...). ([[12|https://phoenixnap.com/blog/prevent-ddos-attacks]])
2. Ensuite, il faudrait sécuriser l'infrastructure réseau. Il s'agit notamment de systèmes avancés de prévention des intrusions et de gestion des menaces, qui combinent pare-feu, VPN, anti-spam, filtrage de contenu, équilibrage de charge et autres couches de techniques de défense contre les DDoS. Ensemble, ils permettent une protection constante et cohérente du réseau pour empêcher une attaque DDoS de se produire. ([[12|https://phoenixnap.com/blog/prevent-ddos-attacks]])
3. De plus, il est essentiel de maintenir une architecture réseau solide. Les entreprises doivent créer des ressources réseau redondantes ; si un serveur est attaqué, les autres peuvent gérer le trafic réseau supplémentaire. Dans la mesure du possible, les serveurs de l'entreprise devraient être situés dans des endroits géographiquement différents. Les ressources dispersées sont plus difficiles à cibler pour les attaquants. ([[12|https://phoenixnap.com/blog/prevent-ddos-attacks]])
4. L'exploitation du cloud peut également être une alternative pour parer à ce genre d'attaque. L'externalisation de la prévention DDoS auprès de fournisseurs de services basés sur le cloud présente plusieurs avantages (beaucoup de bande passante et de ressources, c'est une ressource diffuse (les applications peuvent absorber le trafic nuisible ou malveillant avant même qu'il n'atteigne sa destination), et surveiller par des ingénieurs logiciels dont le travail consiste à surveiller le Web). ([[12|https://phoenixnap.com/blog/prevent-ddos-attacks]])
5. Une autre solution serait d'acheter plus de bande passante. Cela permet de s'assurer que la bande passante est suffisante pour gérer les pics de trafic qui peuvent être causés par une activité malveillante. Cette solution n'est bien sûre pas suffisante, mais cela va juste élever la barre que les attaquants doivent franchir avant de lancer une attaque DDoS réussie. ([[13|https://www.esecurityplanet.com/networks/how-to-prevent-ddos-attacks-tips-to-keep-your-website-safe/]])
6. Il est également conseiller d'intégrer la redondance dans l'infrastructure. Il est intéressant de répartir les serveurs sur plusieurs centres de données avec un bon système d'équilibrage de charge pour distribuer le trafic entre eux (si possible, ces centres de données doivent se trouver dans différents pays, ou au moins différentes régions d'un même pays). Cela rend l'attaque plus difficile pour l'attaquant. ([[13|https://www.esecurityplanet.com/networks/how-to-prevent-ddos-attacks-tips-to-keep-your-website-safe/]])
7. Enfin, on peut également configurer le matériel réseau contre les attaques DDoS, de déployer des modules matériels et logiciels anti-DDoS ou encore déployer un dispositif de protection contre les attaques DDoS. Il existe un certain nombre de modifications simples de la configuration matérielle qu'on peut apporter pour aider à prévenir une attaque DDoS. Comme la configuration du pare-feu ou du routeur pour qu'ils laissent tomber les paquets ICMP entrants, ou bloquent les réponses DNS provenant de l'extérieur du réseau à protéger. Ou  encore l'installation de pare-feu de réseau et de pare-feu d'application web plus spécialisés. ([[13|https://www.esecurityplanet.com/networks/how-to-prevent-ddos-attacks-tips-to-keep-your-website-safe/]])

</pre>

#### Contre-mesure Cybersquat

> Pour prévenir cela :
<pre>

1. On peut commencer par établir une politique pour faire face au problème. Prendre le temps d'élaborer une politique détaillée, puis assurer le suivi par la surveillance et le contrôle. ([[15|https://www.computerworld.com/article/2525768/7-ways-to-protect-your-brand-from-cybersquatters.html]])
2. Bien sur, il faut avoir une marque déposée. C'est la première stratégie de protection, qui consiste à enregistrer la marque auprès de l'Office des brevets et des marques des États-Unis. ([[16|https://www.inc.com/guides/201102/how-to-protect-your-domain-name-from-cybersquatting.html]])
3. C'est également intéressant d'acheter des variantes du nom de domaine en question. De disposer d'un portefeuille de noms de domaine. Le moyen le plus simple et le plus économique de protéger l'entreprise consiste à enregistrer les variations courantes du domaine avant que quelqu'un d'autre ne le fasse et avant que des dommages ne soient causés. Ce sera moins coûteux de payer pour enregistrer les variations du noms de domaines. ([[16|https://www.inc.com/guides/201102/how-to-protect-your-domain-name-from-cybersquatting.html]])
4. Une autre solution consiste à obtenir plus d'une extension. Outre l'enregistrement des erreurs courantes, il est judicieux d'enregistrer toutes les versions courantes du domaine, (.com, .net .biz, .org, .info, ... ; si l'entreprise en question a des affaires en dehors du pays, on peut également acheter .uk par exemple). ([[16|https://www.inc.com/guides/201102/how-to-protect-your-domain-name-from-cybersquatting.html]])

</pre>

##### Contre-mesure Cross-site scripting

> Les vulnérabilités XSS sont difficiles à prévenir, tout simplement parce qu'il existe de nombreux vecteurs où une attaque XSS peut être utilisée dans la plupart des applications. Comme XSS n'affecte que l'utilisateur du site Web, cela rend less vulnérabilités plus difficiles à détecter et encore plus difficiles à corriger. Il n'existe pas de norme ou de stratégie unique pour prévenir les attaques par script intersite. ([[9|https://www.checkmarx.com/blog/3-ways-prevent-xss/]]) Mais voici une liste non exhaustive de solutions à mettre en place pour prévenir les vulnérabilités au mieux :
<pre>

1. La première méthode à mettre en place est l'échappement des entrées utilisateur. L'échappement des données consiste à prendre les données reçues par une application et à s'assurer qu'elles sont sécurisées avant de les rendre à l'utilisateur final. En échappant les données de l'utilisateur, les caractères clés des données reçues par une page Web ne pourront pas être interprétés de manière malveillante. ([[9|https://www.checkmarx.com/blog/3-ways-prevent-xss/]])
2. Ensuite, il est intéressant de valider les données.  Il faut s'attendre à ce que toute donnée non fiable soit malveillante. Une donné non fiable est tout ce qui provient de l'extérieur du système et sur lequel nous n'avons pas un contrôle absolu (ex. : données de formulaire, chaînes de requête, cookies, autres en-têtes de requête, données provenant d'autres systèmes, ...).
La validation des entrées consiste à s'assurer qu'une application rend les bonnes données et empêche les données malveillantes de nuire au site, à la base de données et aux utilisateurs. Bien que la liste blanche et la validation des entrées soient plus souvent associées à l'injection SQL, elles peuvent également être utilisées comme méthode supplémentaire de prévention des XSS. Alors que la liste noire, ou l'interdiction de certains caractères prédéterminés dans les entrées utilisateur, n'autorise que les mauvais caractères connus, la liste blanche n'autorise que les bons caractères connus et constitue une meilleure méthode de prévention des attaques XSS et autres. 
Toutefois, la validation des entrées n'est pas une méthode de prévention primaire pour les vulnérabilités telles que le XSS et l'injection SQL, mais elle permet de réduire les effets si un attaquant découvre une telle vulnérabilité. ([[9|https://www.checkmarx.com/blog/3-ways-prevent-xss/]])
3. Il faut coder les données en HTML à chaque fois que l'on rend des données fournies par l'utilisateur dans le corps du document. Cependant, cela n'empêche pas toujours le XSS si l'on place des données fournies par l'utilisateur dans des attributs de balises HTML. Si l'on veut placer des données fournies par l'utilisateur dans des attributs de balises HTML, il faut s'assurer de toujours utiliser des guillemets autour des attributs. ([[17|https://medium.com/codelighthouse/xss-what-it-is-how-it-works-and-how-to-prevent-it-454629e3a0da]])
4. Il est également possible d'utiliser une bibliothèque de codage de sécurité. Pour de nombreux langages et frameworks, il existe des bibliothèques de codage de sécurité qui peuvent aider à prévenir les XSS. Par exemple, l'OWASP propose une telle bibliothèque pour Java. ([[17|https://medium.com/codelighthouse/xss-what-it-is-how-it-works-and-how-to-prevent-it-454629e3a0da]])
5. Et enfin, on peut utiliser un pare-feu d'application Web. Cela peut sembler exagéré, mais il existe des pare-feu d'applications Web conçus pour prévenir spécifiquement les attaques Web courantes telles que les XSS et les injections SQL. L'utilisation d'un pare-feu d'application Web (WAF) n'est pas nécessaire pour la plupart des applications, mais pour les applications qui nécessitent une sécurité renforcée, ils peuvent constituer une ressource importante. ([[17|https://medium.com/codelighthouse/xss-what-it-is-how-it-works-and-how-to-prevent-it-454629e3a0da]])

</pre>

##### HTTPS

> L'HyperText Transfer Protocol Secure (protocole de transfert hypertextuel sécurisé) est la combinaison du HTTP avec une couche de chiffrement comme SSL ou TLS, où ces derniers permettent donc de crypter les données. <br>
HTTPS permet au visiteur de vérifier l'identité du site web auquel il accède, grâce à un certificat d'authentification émis par une autorité tierce, réputée fiable (et faisant généralement partie de la liste blanche des navigateurs internet). Il garantit théoriquement la confidentialité et l'intégrité des données envoyées par l'utilisateur (notamment des informations entrées dans les formulaires) et reçues du serveur. Il peut permettre de valider l'identité du visiteur, si celui-ci utilise également un certificat d'authentification client. ([[a|https://fr.wikipedia.org/wiki/HyperText_Transfer_Protocol_Secure]])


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

L'étape la plus importante afin de sécuriser notre site web est de notre mettre en place l'HTTPS.
Pour ce faire, nous avons utilisé le module mode_ssl.c, qui permet une cryptographie forte utilisant les protocoles Secure Sockets Layer (SSL) et Transport Layer Security (TLS). Ce module assure la prise en charge de SSL v3 et TLS v1.x pour le serveur HTTP Apache. Il s'appuie sur OpenSSL pour fournir le moteur de cryptographie.([[18|https://httpd.apache.org/docs/current/mod/mod_ssl.html]])

Tout premièrement, un contrat SSL est généré grâce à la commande suivante ; <br>
```openssl req -new -x509 -days 365 -nodes -out /etc/ssl/certs/mailserver.crt -keyout /etc/ssl/private/mailserver.key``` <br>
Pour plus d'informations, voir la [[documentation|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-Web#configuration-g%C3%A9n%C3%A9rale-%C3%A0-respecter]].

Ensuite, nous avons écrit les instructions permettant de préciser le chemin du contrat SSL généré ci_dessus :
```shell
SSLEngine on
SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
```

(Instructions que l'on peut retrouver par exemple dans le fichier [[www-ssl.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www-ssl.conf]])

Et pour finir, il est nécessaire de préciser dans le fichier de configuration du site en question (par exemple dans le fichier [[www.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www.conf]]) que la redirection est activée, ainsi que l'adresse vers laquelle les utilisateurs seront redirigés :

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
