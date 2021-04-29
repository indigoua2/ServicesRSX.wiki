# Analyse de sécurité

## Identification des risques pour le service WEB

Il existe une infinité d'attaques dangereuses pour les services web. Vous retrouverez ci-dessus quelques unes de ces attaques.
<br>

<details> 
<summary>&emsp; Injection SQL</summary> <br>

> L'```INJECTION SQL``` est l'une des attaque les plus courantes que l'on peut retrouver. Cette dernière est une attaque d'application web où l'attaquant "injecte" des instructions SQL qui vont manipuler ou accéder aux données de l'application. ([[1|https://www.stackhawk.com/blog/what-is-sql-injection/]]
) <br><br>
Il existe plusieurs types d'injection SQL, mais ils impliquent tous qu'un attaquant insère du SQL arbitraire dans une requête de base de données d'une application web. La forme la plus simple d'injection SQL est la saisie par l'utilisateur. Les applications Web acceptent généralement les entrées de l'utilisateur par le biais d'un formulaire, et le frontend transmet les entrées de l'utilisateur à la base de données backend pour un traitement. Si l'application Web ne parvient pas à "nettoyer" les données saisies par l'utilisateur, un attaquant peut injecter le code SQL de son choix dans la base de données backend et supprimer, copier ou modifier le contenu de celle-ci. ([[2|https://www.csoonline.com/article/3257429/what-is-sql-injection-how-these-attacks-work-and-how-to-prevent-them.html]]) <br><br>
Un attaquant peut également modifier les cookies pour empoisonner la requête de la base de données d'une application web. Les cookies stockent localement des informations sur l'état du client, et les applications web chargent généralement les cookies et traitent ces informations. Un utilisateur malveillant, ou un logiciel malveillant, peut modifier les cookies pour injecter du SQL dans la base de données dorsale. ([[2|https://www.csoonline.com/article/3257429/what-is-sql-injection-how-these-attacks-work-and-how-to-prevent-them.html]]) <br><br>
Les variables du serveur telles que les en-têtes HTTP peuvent aussi être utilisées comme vecteur d'attaque par injection SQL. Des en-têtes falsifiés contenant du code SQL arbitraire peuvent injecter ce code dans la base de données si l'application web ne parvient pas à assainir également ces entrées. ([[2|https://www.csoonline.com/article/3257429/what-is-sql-injection-how-these-attacks-work-and-how-to-prevent-them.html]])
>
</details> 


<details> 
<summary>&emsp; DDoS</summary> <br>

> L'attaque ```DDoS```, ou déni de service distribué est également un attaque que l'on peut retrouver à l'encontre des sites web. Le but de cette attaque est de rendre indisponible un service web en le surchargeant, soit en saturant sa bande passante, soit en épuisant ses ressources en lançant un très grand nombre de sessions, de requêtes, de traitements … Le site pourrait également servir de serveur de rebond pour attaquer la véritable cible, le site sera alors également impacté. ([[3|https://actu.alfa-safety.fr/produit/hebergement-web-produit/comment-garantir-la-securite-dun-site-web/]]) <br><br>
Les attaques peuvent être effectuées de plusieurs manières différentes. Les botnets, qui sont de vastes réseaux d'ordinateurs, sont souvent utilisés pour mener des attaques DDoS. Ils sont généralement composés d'ordinateurs compromis (par exemple, des IoT, des serveurs, des stations de travail, des routeurs, ...) qui sont contrôlés par un serveur central. Les attaques DDoS peuvent également provenir de dizaines de milliers d'ordinateurs en réseau qui ne sont pas compromis. Au contraire, ils sont mal configurés ou simplement incités à participer à un botnet, alors qu'ils fonctionnent normalement. ([[4|https://www.comptia.org/content/guides/what-is-a-ddos-attack-how-it-works]])
> 
</details> 


<details> 
<summary>&emsp; Defacing</summary> <br>

> Le ```DEFACING```, ou défiguration de sites consiste à modifier l'apparence visuelle d’un site ou d'une page web pour y apposer sa marque, ou déposer un message hostile. Cela va surtout concerner les sites à forte exposition et notoriété, ou portant sur des sujets d’actualité ou polémiques. ([[3|https://actu.alfa-safety.fr/produit/hebergement-web-produit/comment-garantir-la-securite-dun-site-web/]]) On peut considérer la défiguration comme une sorte de graffiti électronique et, comme d'autres formes de vandalisme, elle est utilisée pour diffuser des messages par des "cyberprotestateurs" ou des hacktivistes à motivation politique. Le défigurage de sites Web peut consister à ajouter du contenu douteux, à supprimer ou à modifier le contenu pour le rendre douteux, ou à inclure des références absurdes ou fantaisistes à des sites Web ou à des référentiels modifiables publiquement afin de nuire à leur réputation. ([[5|https://en.wikipedia.org/wiki/Website_defacement]])
> 
</details> 


<details> 
<summary>&emsp; Cybersquat</summary> <br>

> L'usurpation d’identité numérique, appelée ```CYBERSQUAT``` ([[6|https://www.generali.fr/entreprise/risque-numerique-fiches-pratiques/6-securite-site-web/]]) est l'enregistrement, le trafic ou l'utilisation d'un nom de domaine Internet avec l'intention de mauvaise foi de profiter de l'achalandage (?? synonyme) d'une marque appartenant à quelqu'un d'autre. Le cybersquatteur propose ensuite de vendre le domaine à la personne ou à la société propriétaire d'une marque commerciale contenue dans le nom à un prix exagéré. ([[7|https://en.wikipedia.org/wiki/Cybersquatting]])
> 
</details> 


<details> 
<summary>&emsp; Cross-site scripting</summary> <br>

> Le ```CROSS-SITE SCRIPTING``` (XSS). L'objectif est d'injecter du contenu dans une page qui corrompt le navigateur de la cible. Le pirate peut ainsi modifier la page web selon ses envies, voler des informations sur les cookies, récupérer des données sensibles ou y injecter un code malveillant dans le but, par exemple, de contrôler l’ordinateur de sa victime à distance. ([[8|https://www.pandasecurity.com/fr/mediacenter/malware/attaques-informatiques-courantes/]]) Le concept est donc d'inciter une application à envoyer un script malveillant par le biais du navigateur, qui croit que ce script provient d'un site web de confiance. Chaque fois qu'un utilisateur final accède à la page concernée, son navigateur télécharge et exécute le script malveillant comme s'il faisait partie de la page. Dans la majorité des attaques XSS, l'attaquant tente de détourner la session de l'utilisateur en volant ses cookies et ses jetons de session, ou profite de l'occasion pour diffuser des logiciels malveillants et des scripts malveillants. ([[9|https://www.checkmarx.com/blog/3-ways-prevent-xss/]])
> 
</details> 



## Contre-mesures possibles pour sécuriser le service WEB

<details>
<summary>&emsp; Contre-mesure Injection SQL</summary> <br>

> Solutions pour prévenir les ```injection SQL``` :
> 1. Une première solution serait d'implémenter un pare-feu d'application Web (WAF). Ce dernier peut détecter et bloquer les attaques par injection SQL de base. ([[2|https://www.csoonline.com/article/3257429/what-is-sql-injection-how-these-attacks-work-and-how-to-prevent-them.html]])
> 2. On peut aussi mettre en place des systèmes de détection d'intrusion (IDS). Qu'ils soient basés sur le réseau ou sur l'hôte, ils peuvent être réglés pour détecter les attaques par injection SQL. Les IDS basés sur le réseau peuvent surveiller toutes les connexions au serveur de base de données et signaler toute activité suspecte. Un IDS basé sur l'hôte peut surveiller les journaux du serveur Web et alerter lorsque quelque chose d'étrange se produit. ([[2|https://www.csoonline.com/article/3257429/what-is-sql-injection-how-these-attacks-work-and-how-to-prevent-them.html]])
> 3. C'est également important de nettoyer les entrées de la base de données. Toute entrée dans la base de données de l'application Web doit être considérée comme indigne de confiance et traitée en conséquence. ([[2|https://www.csoonline.com/article/3257429/what-is-sql-injection-how-these-attacks-work-and-how-to-prevent-them.html]])
> 4. De plus, il est primordial de limiter les privilèges des comptes. De donner à l'application web les privilèges minimums dont elle a besoin pour fonctionner. ([[2|https://www.csoonline.com/article/3257429/what-is-sql-injection-how-these-attacks-work-and-how-to-prevent-them.html]]) Si un site Wev n'a besoin que d'extraire du contenu web d'une base de données à l'aide de l'instruction SELEC, il est inutile de donner aux identifiants de connexion à la base de données du site Web d'autres privilèges comme les privilèges INSERT, UPDATE ou DELETE. Dans de nombreux cas, ces privilèges peuvent être gérés à l'aide de rôles de base de données appropriés pour les comptes.  Ne surtout pas permettre à l'application Web de se connecter à la base de données avec des privilèges d'administrateur. ([[10|https://security.berkeley.edu/education-awareness/how-protect-against-sql-injection-attacks]])
> 5. Bien sur, il va de soi qu'il faut maintenir  à jour tous les composants logiciels des applications Web, que ce soit les bibliothèques, les plug-ins, les frameworks, les logiciels de serveur Web ou encore de serveur de base de données, avec les derniers correctifs de sécurité disponibles auprès des fournisseurs. ([[10|https://security.berkeley.edu/education-awareness/how-protect-against-sql-injection-attacks]])
> 6. Il est également judicieux d'éviter d'utiliser des comptes de base de données partagés entre différents sites ou applications Web. 
> 7. Pour finir, un dernier conseil serait de configurer des rapports et des traitements d'erreurs appropriés sur le serveur web et dans le code, afin que les messages d'erreur de la base de données ne soient jamais envoyés au navigateur web du client. Les attaquants peuvent exploiter les détails techniques des messages d'erreur verbeux pour ajuster leurs requêtes en vue d'une exploitation réussie. ([[10|https://security.berkeley.edu/education-awareness/how-protect-against-sql-injection-attacks]])
> 
</details>


<details>
<summary>&emsp; Contre-mesure DDoS</summary> <br>

> Solutions pour prévenir les ```DDoS``` :
> 1. La première chose à faire, pour atteindre une atténuation des DDoS, serait de définir les conditions normales du trafic réseau en identifiant les "modèles de trafic" qui sont importants pour l'identification et l'alerte des menaces. L'atténuation des attaques DDoS implique également de distinguer le trafic entrant pour séparer le trafic humain des bots de type humain et des navigateurs Web piratés. Cette méthode est réalisée en comparant les signatures et en analysant divers attributs du trafic, notamment les adresses IP, les variantes de cookies, les en-têtes HTTP et les empreintes JavaScript. ([[11|https://www.blockdos.net/what-is-ddos-protection-secure-ddos-attacks/]]) Lorsque le DDoS frappe, il n'y a pas de temps pour réfléchir aux meilleures mesures à prendre. Celles-ci doivent être définies à l'avance, pour permettre des réactions rapides et éviter tout impact (faire donc, au préalable, une liste de contrôle des systèmes par exemple. Ou encore former une équipe d'intervention, féfinir les procédures de notification et d'escalade, inclure la liste des contacts internes et externes qui doivent être informés de l'attaque, ...). ([[12|https://phoenixnap.com/blog/prevent-ddos-attacks]])
> 2. Ensuite, il faudrait sécuriser l'infrastructure réseau. Il s'agit notamment de systèmes avancés de prévention des intrusions et de gestion des menaces, qui combinent pare-feu, VPN, anti-spam, filtrage de contenu, équilibrage de charge et autres couches de techniques de défense contre les DDoS. Ensemble, ils permettent une protection constante et cohérente du réseau pour empêcher une attaque DDoS de se produire. ([[12|https://phoenixnap.com/blog/prevent-ddos-attacks]])
> 3. De plus, il est essentiel de maintenir une architecture réseau solide. Les entreprises doivent créer des ressources réseau redondantes ; si un serveur est attaqué, les autres peuvent gérer le trafic réseau supplémentaire. Dans la mesure du possible, les serveurs de l'entreprise devraient être situés dans des endroits géographiquement différents. Les ressources dispersées sont plus difficiles à cibler pour les attaquants. ([[12|https://phoenixnap.com/blog/prevent-ddos-attacks]])
> 4. L'exploitation du cloud peut également être une alternative pour parer à ce genre d'attaque. L'externalisation de la prévention DDoS auprès de fournisseurs de services basés sur le cloud présente plusieurs avantages (beaucoup de bande passante et de ressources, c'est une ressource diffuse (les applications peuvent absorber le trafic nuisible ou malveillant avant même qu'il n'atteigne sa destination), et surveiller par des ingénieurs logiciels dont le travail consiste à surveiller le Web). ([[12|https://phoenixnap.com/blog/prevent-ddos-attacks]])
> 5. Une autre solution serait d'acheter plus de bande passante. Cela permet de s'assurer que la bande passante est suffisante pour gérer les pics de trafic qui peuvent être causés par une activité malveillante. Cette solution n'est bien sûre pas suffisante, mais cela va juste élever la barre que les attaquants doivent franchir avant de lancer une attaque DDoS réussie. ([[13|https://www.esecurityplanet.com/networks/how-to-prevent-ddos-attacks-tips-to-keep-your-website-safe/]])
> 6. Il est également conseiller d'intégrer la redondance dans l'infrastructure. Il est intéressant de répartir les serveurs sur plusieurs centres de données avec un bon système d'équilibrage de charge pour distribuer le trafic entre eux (si possible, ces centres de données doivent se trouver dans différents pays, ou au moins différentes régions d'un même pays). Cela rend l'attaque plus difficile pour l'attaquant. ([[13|https://www.esecurityplanet.com/networks/how-to-prevent-ddos-attacks-tips-to-keep-your-website-safe/]])
> 7. Enfin, on peut également configurer le matériel réseau contre les attaques DDoS, de déployer des modules matériels et logiciels anti-DDoS ou encore déployer un dispositif de protection contre les attaques DDoS. Il existe un certain nombre de modifications simples de la configuration matérielle qu'on peut apporter pour aider à prévenir une attaque DDoS. Comme la configuration du pare-feu ou du routeur pour qu'ils laissent tomber les paquets ICMP entrants, ou bloquent les réponses DNS provenant de l'extérieur du réseau à protéger. Ou  encore l'installation de pare-feu de réseau et de pare-feu d'application web plus spécialisés. ([[13|https://www.esecurityplanet.com/networks/how-to-prevent-ddos-attacks-tips-to-keep-your-website-safe/]])
> 
</details>


<details>
<summary>&emsp; Contre-mesure Defacing</summary> <br>

> Solutions pour prévenir le ```defacing``` :
> 1. L'un des moyens d'éviter la dégradation des sites Web consiste à choisir soigneusement les plug-ins et applications. Il est important de s'assurer que chacun d'entre eux apporte une valeur ajoutée au site Web et ne soit utilisé que ce qui est nécessaire. ([[14|https://www.sitelock.com/blog/website-defacement-prevention/]])
> 2. Il est également important de limiter les niveaux d'accès. Si plusieurs personnes se connectent au site Web pour apporter des modifications au contenu, il faut limiter le type d'accès dont dispose chaque personne supplémentaire. Limiter l'accès complet au contenu peut empêcher une dégradation du site Web causée par une erreur humaine (comme les mots de passe faibles). ([[14|https://www.sitelock.com/blog/website-defacement-prevention/]]) 
> 3. On peut également analyser le code source du site en question. Avec une formation technique, il est possible de vérifier manuellement la présence de logiciels malveillants sur le site. ([[14|https://www.sitelock.com/blog/website-defacement-prevention/]]) 
> 4. Et pour finir, le dernier conseil serait d'installer un scanner automatique de sites Web. Un scanner de site Web automatisé est essentiel pour une maintenance régulière qui ne prendra que peu de temps. Ce type de scanner peut détecter toute activité suspecte dès qu'elle se produit. Il pourra surveiller les fichiers et la base de données du site Web, corriger les vulnérabilités et supprimer automatiquement les logiciels malveillants et le spam lorsqu'ils sont détectés. ([[14|https://www.sitelock.com/blog/website-defacement-prevention/]]) 
> 
</details>


<details>
<summary>&emsp; Contre-mesure Cybersquat</summary> <br>

> Solutions pour prévenir le ```cybersquat``` :
> 1. On peut commencer par établir une politique pour faire face au problème. Prendre le temps d'élaborer une politique détaillée, puis assurer le suivi par la surveillance et le contrôle. ([[15|https://www.computerworld.com/article/2525768/7-ways-to-protect-your-brand-from-cybersquatters.html]])
> 2. Bien sur, il faut avoir une marque déposée. C'est la première stratégie de protection, qui consiste à enregistrer la marque auprès de l'Office des brevets et des marques des États-Unis. ([[16|https://www.inc.com/guides/201102/how-to-protect-your-domain-name-from-cybersquatting.html]])
> 3. C'est également intéressant d'acheter des variantes du nom de domaine en question. De disposer d'un portefeuille de noms de domaine. Le moyen le plus simple et le plus économique de protéger l'entreprise consiste à enregistrer les variations courantes du domaine avant que quelqu'un d'autre ne le fasse et avant que des dommages ne soient causés. Ce sera moins coûteux de payer pour enregistrer les variations du noms de domaines. ([[16|https://www.inc.com/guides/201102/how-to-protect-your-domain-name-from-cybersquatting.html]])
> 4. Une autre solution consiste à obtenir plus d'une extension. Outre l'enregistrement des erreurs courantes, il est judicieux d'enregistrer toutes les versions courantes du domaine, (.com, .net .biz, .org, .info, ... ; si l'entreprise en question a des affaires en dehors du pays, on peut également acheter .uk par exemple). ([[16|https://www.inc.com/guides/201102/how-to-protect-your-domain-name-from-cybersquatting.html]])
> 
</details>


<details>
<summary>&emsp; Contre-mesure Cross-site scripting</summary> <br>

> Solutions pour prévenir le ```cross-site scripting``` :
> Les vulnérabilités XSS sont difficiles à prévenir, tout simplement parce qu'il existe de nombreux vecteurs où une attaque XSS peut être utilisée dans la plupart des applications. Comme XSS n'affecte que l'utilisateur du site Web, cela rend less vulnérabilités plus difficiles à détecter et encore plus difficiles à corriger. Il n'existe pas de norme ou de stratégie unique pour prévenir les attaques par script intersite. ([[9|https://www.checkmarx.com/blog/3-ways-prevent-xss/]]) Mais voici une liste non exhaustive de solutions à mettre en place pour prévenir les vulnérabilités au mieux :
> 1. La première méthode à mettre en place est l'échappement des entrées utilisateur. L'échappement des données consiste à prendre les données reçues par une application et à s'assurer qu'elles sont sécurisées avant de les rendre à l'utilisateur final. En échappant les données de l'utilisateur, les caractères clés des données reçues par une page Web ne pourront pas être interprétés de manière malveillante. ([[9|https://www.checkmarx.com/blog/3-ways-prevent-xss/]])
> 2. Ensuite, il est intéressant de valider les données.  Il faut s'attendre à ce que toute donnée non fiable soit malveillante. Une donné non fiable est tout ce qui provient de l'extérieur du système et sur lequel nous n'avons pas un contrôle absolu (ex. : données de formulaire, chaînes de requête, cookies, autres en-têtes de requête, données provenant d'autres systèmes, ...).
La validation des entrées consiste à s'assurer qu'une application rend les bonnes données et empêche les données malveillantes de nuire au site, à la base de données et aux utilisateurs. Bien que la liste blanche et la validation des entrées soient plus souvent associées à l'injection SQL, elles peuvent également être utilisées comme méthode supplémentaire de prévention des XSS. Alors que la liste noire, ou l'interdiction de certains caractères prédéterminés dans les entrées utilisateur, n'autorise que les mauvais caractères connus, la liste blanche n'autorise que les bons caractères connus et constitue une meilleure méthode de prévention des attaques XSS et autres. 
Toutefois, la validation des entrées n'est pas une méthode de prévention primaire pour les vulnérabilités telles que le XSS et l'injection SQL, mais elle permet de réduire les effets si un attaquant découvre une telle vulnérabilité. ([[9|https://www.checkmarx.com/blog/3-ways-prevent-xss/]])
> 3. Il faut coder les données en HTML à chaque fois que l'on rend des données fournies par l'utilisateur dans le corps du document. Cependant, cela n'empêche pas toujours le XSS si l'on place des données fournies par l'utilisateur dans des attributs de balises HTML. Si l'on veut placer des données fournies par l'utilisateur dans des attributs de balises HTML, il faut s'assurer de toujours utiliser des guillemets autour des attributs. ([[17|https://medium.com/codelighthouse/xss-what-it-is-how-it-works-and-how-to-prevent-it-454629e3a0da]])
> 4. Il est également possible d'utiliser une bibliothèque de codage de sécurité. Pour de nombreux langages et frameworks, il existe des bibliothèques de codage de sécurité qui peuvent aider à prévenir les XSS. Par exemple, l'OWASP propose une telle bibliothèque pour Java. ([[17|https://medium.com/codelighthouse/xss-what-it-is-how-it-works-and-how-to-prevent-it-454629e3a0da]])
> 5. Et enfin, on peut utiliser un pare-feu d'application Web. Cela peut sembler exagéré, mais il existe des pare-feu d'applications Web conçus pour prévenir spécifiquement les attaques Web courantes telles que les XSS et les injections SQL. L'utilisation d'un pare-feu d'application Web (WAF) n'est pas nécessaire pour la plupart des applications, mais pour les applications qui nécessitent une sécurité renforcée, ils peuvent constituer une ressource importante. ([[17|https://medium.com/codelighthouse/xss-what-it-is-how-it-works-and-how-to-prevent-it-454629e3a0da]])
> 
</details>


<details>
<summary>&emsp; HTTPS</summary>

> L'```HyperText Transfer Protocol Secure``` (protocole de transfert hypertextuel sécurisé) est la combinaison du HTTP avec une couche de chiffrement comme SSL ou TLS, où ces derniers permettent donc de crypter les données. <br>
HTTPS permet au visiteur de vérifier l'identité du site web auquel il accède, grâce à un certificat d'authentification émis par une autorité tierce, réputée fiable (et faisant généralement partie de la liste blanche des navigateurs internet). Il garantit théoriquement la confidentialité et l'intégrité des données envoyées par l'utilisateur (notamment des informations entrées dans les formulaires) et reçues du serveur. Il peut permettre de valider l'identité du visiteur, si celui-ci utilise également un certificat d'authentification client. ([[a|https://fr.wikipedia.org/wiki/HyperText_Transfer_Protocol_Secure]])
>
</details>


## Justification et contre-mesures mises en place pour le service WEB

Plusieurs éléments ont été mis en place afin d'assurer la sécurité de notre service web. Cela va de scripts complets implémentés à de simples instructions placées dans les fichiers de configuration.

<details>
<summary>&emsp; HTTPS</summary><br>

L'étape la plus importante afin de sécuriser notre site web est de notre mettre en place l'HTTPS.
Pour ce faire, nous avons utilisé le module mode_ssl.c, qui permet une cryptographie forte utilisant les protocoles Secure Sockets Layer (SSL) et Transport Layer Security (TLS). Ce module assure la prise en charge de SSL v3 et TLS v1.x pour le serveur HTTP Apache. Il s'appuie sur OpenSSL pour fournir le moteur de cryptographie.([[18|https://httpd.apache.org/docs/current/mod/mod_ssl.html]])

1. Tout premièrement, un contrat SSL est généré grâce à la commande suivante ; <br>
```openssl req -new -x509 -days 365 -nodes -out /etc/ssl/certs/mailserver.crt -keyout /etc/ssl/private/mailserver.key``` <br>
Pour plus d'informations, voir la [[documentation|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-Web#configuration-g%C3%A9n%C3%A9rale-%C3%A0-respecter]]. <br><br>

2. Ensuite, nous avons écrit les instructions permettant de préciser le chemin du contrat SSL généré ci_dessus :
```shell
SSLEngine on
SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
```
&emsp; (Instructions que l'on peut retrouver par exemple dans le fichier [[www-ssl.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www-ssl.conf]]) <br><br>

3. Et pour finir, il est nécessaire de préciser dans le fichier de configuration du site en question (par exemple dans le fichier [[www.conf|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/www.conf]]) que la redirection est activée, ainsi que l'adresse vers laquelle les utilisateurs seront redirigés :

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


<details>
<summary>&emsp; Injections SQL</summary><br>

Le site dynamique b2b.ephec-ti.be possédant un formulaire, nous avons donc besoin de protéger la base de données des injections SQL (le formulaire est implémenté dans la page [[b2b.php|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/b2b.php]] et l'insertion des données ainsi que la sécurisation de celles-ci se retrouvent dans la page [[action.php|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/WEB/b2b.php]]). Pour ce faire, différents éléments ont été pu être mis en place :

```1. MySQLi```
> La sécurité et les fonctions de débogage sont améliorées dans MySQLi, alors qu'elles sont comparativement plus faibles dans MySQL. ([[24|https://www.tutorialspoint.com/advantages-of-using-mysqli-over-mysql]]) <br>
La bibliothèques MySQLi offre une sécurité contre les injections SQL (échappement approprié / liaison des paramètres avec les instructions préparées lorsque cela est nécessaire, ...). ([[25|https://stackoverflow.com/questions/16647851/which-method-is-more-secure-between-mysqli-and-pdo]])
```php
$connexion = mysqli_connect(adresse_serveur, nom_utlisateur, mot_de_passe, nom_bdd) ;
mysqli_close($connexion);
```
>
<br>

```2. Escape Strings```
> Il est également intéressant de retirer les caractères spéciaux dans les chaînes de caractères entrées par un utilisateur. <br>
Comme la fonction mysqli_real_escape_string(), qui permet de supprimer les caractères spéciaux qui peuvent être utilisés dans les instructions SQL. ([[26|https://codingstatus.com/how-to-prevent-sql-injection-in-php/#Way_to_Prevent_SQL_Injection_in_PHP]]) 
Cette fonction prend également en compte le jeu de caractères actuel de la connexion. ([[27|https://www.lionblogger.com/ways-to-prevent-sql-injection-attacks-in-php/]])
```php
mysqli_real_escape_string($connexion,$_POST["nom"]);
```
> 
<br>

```3. User Input Validation```
> trim() et strip_tags() sont les moyens conventionnels de filtrer votre entrée. trim() est utilisé pour supprimer les espaces du début et de la fin d'une chaîne de caractères. strip_tags() est utilisé pour supprimer les balises HTML et PHP. <br>
Ces deux fonctions combinées peuvent aider à supprimer les codes et espaces supplémentaires généralement utilisés par les pirates informatiques. ([[27|https://www.lionblogger.com/ways-to-prevent-sql-injection-attacks-in-php/]]) <br>
On peut y également y ajouter htmlspecialchars(), qui permet de remplacer certains caractères qui ont des significations spéciales en HTML par des entités HTML, pour conserver leurs significations. Cette fonction retourne donc une chaîne de caractères avec ces modifications. ([[28|https://www.php.net/manual/fr/function.htmlspecialchars.php]])
```php
function legal_input($value) {
       $value = trim($value);
       $value = stripslashes($value);
       $value = htmlspecialchars($value);
       return $value;
}
```
> 
<br>

```4. Prepared Statements```
> Le moyen le plus simple de prévenir les attaques par injection SQL en PHP est d'utiliser les "Prepared Statements".([[27|https://www.lionblogger.com/ways-to-prevent-sql-injection-attacks-in-php/]])
Ceux-ci offrent plusieurs avantages.
D'une part, ils sont plus rapide qu'un requête lorsque l'exécution est répétée, car la création d'un objet PreparedStatement entraîne sa précompilation dans la base de données. Ainsi, il ne doit pas être recompilé pendant l'exécution, encore et encore. ([[29|https://www.careerride.com/JDBC-PreparedStatement.aspx]]) <br>
D'une autre part, cela permet que la requête et les données soient envoyées séparément au serveur de la base de données. Cela permet déjà une sécurité supérieure, puisque la racine du problème de l'injection SQL réside dans le mélange du code et des données. ([[30|https://stackoverflow.com/questions/8263371/how-can-prepared-statements-protect-from-sql-injection-attacks]])<br>
Et enfin, les placeholders sont remplacés par les données utilisateurs **après** que la requête ai été précompilée, de sorte que la requête finale ne repassera pas par la phase de compilation. Pour cette raison, les données fournies par l'utilisateur seront toujours interprétées comme une simple chaîne de caractères et ne pourront pas modifier la logique de la requête originale. Ainsi, la requête sera à l'abri des vulnérabilités d'injection SQL pour ces données. ([[31|https://www.hackedu.com/blog/how-to-prevent-sql-injection-vulnerabilities-how-prepared-statements-work]])
```php
$nom = legal_input(mysqli_real_escape_string($connexion,$_POST["nom"]));
$prix = legal_input(mysqli_real_escape_string($connexion,$_POST["prix"]));

$commande = $connexion->prepare( "INSERT INTO jeux (nom_jeu, prix) VALUES (?, ?)");
$commande->bind_param("sd", $nom, $prix);
```
> 

</details>


<h6>Toutes les sources utiles à l'analyse de la sécurisation du service web peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-Web#analyse-s%C3%A9curit%C3%A9]].</h6>