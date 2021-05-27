# Analyse de sécurité

## Identification des risques pour le service MAIL

Vous retrouverez ci-dessus quelques unes des attaques possibles contre les mails.
<br>


### Spam 

 Le ```SPAM``` est la forme la plus connue d'attaque par courrier électronique. <br>
Il est vrai, dans une certaine mesure, que certains de ces courriels sont réellement inoffensifs du point de vue de l'utilisateur final.  <br>
Toutefois, avec le bon type d'attaque planifiée, le spamming peut s'avérer fatal pour les entreprises, voire pour les utilisateurs. Si un pirate parvient à prendre le contrôle de la messagerie d'une organisation, il peut envoyer des courriels non sollicités à un nombre encore plus important de personnes. <br>
Pire encore, puisque les courriels sont envoyés à partir d'adresses légitimes, les pirates pourraient profiter de la situation et envoyer des courriels avec une attaque de phishing ou en y joignant un virus, infectant ainsi un grand nombre d'utilisateurs simultanément. ([[1|https://www.cloudsecuretech.com/types-of-email-attacks-and-the-damage-they-can-cause/]])



### Phishing <br>

Le ```PHISHING``` est l'un des vecteurs d'attaque qui se développe le plus rapidement. <br>	
Le hameçonnage désigne toute tentative visant à tromper quelqu'un par e-mail. Les objectifs sont vastes : essayer d'extorquer de l'argent aux gens, récupérer des informations sensibles, voire télécharger involontairement un malware. Les auteurs de ces attaques feront appel aux mensonges, à la tromperie, à la contrefaçon, voire à la manipulation pour parvenir à leurs fins. Pour cette raison, le hameçonnage est également appelé ingénierie sociale : un type d'attaque qui se base sur la vulnérabilité humaine et non sur un défaut matériel ou logiciel pour fonctionner. ([[2|https://www.avg.com/fr/signal/what-is-phishing]])



### POP3 et IMAP non cryptés<br>

Les deux principaux protocoles associés à la récupération des e-mails sont le Post Office Protocol 3 ; ```POP3``` et l'Internet Message Access Protocol ; ```IMAP```. Ces deux protocoles se connectent à un serveur de courrier électronique pour télécharger les nouveaux messages par le biais d'une connexion TCP/IP.  <br> <br>
L'un des principaux défauts d'IMAP et de POP3 est le processus de connexion qui permet à l'utilisateur de se connecter par des voies non cryptées, ce qui fait que les informations d'identification sont envoyées en clair sur le réseau. C'est une grande faiblesse car les mots de passe des utilisateurs sont transmis en clair par le serveur de messagerie, ce qui les rend facilement accessibles aux pirates et aux personnes mal intentionnées. ([[3|https://www.vircom.com/blog/top-10-tips-to-secure-your-email-server/]]) <br> <br>
Les récents outils de piratage exposés par les Shadow Brokers au début de l'année fournissent des techniques pour prendre le contrôle du Wi-Fi d'un hôtel et, une fois le contrôle établi, l'attaquant peut collecter les informations d'identification de l'utilisateur sans même que celui-ci ait à saisir les données lorsqu'il se connecte au réseau de l'hôtel.  <br> <br>
Il existe des attaques transmises par le réseau contre les services d'écoute IMAP et POP3, comme l'exploit "EMPHASISMINE" du serveur Domino d'IBM, qui permet un accès privilégié pour exécuter du code sur le serveur Domino9. ([[4|https://www.f5.com/labs/articles/threat-intelligence/academic-research-a-survey-of-email-attacks]])

### SMTP en clair <br>

Le protocole responsable de la transmission ou de l'envoi de courrier électronique est le Simple Mail Transfer Protocol ; ```SMTP```. Les serveurs et les clients SMTP communiquent normalement en clair sur Internet. Dans de nombreux cas, cette communication passe par un ou plusieurs routeurs qui ne sont pas contrôlés ou auxquels aucune des parties ne fait confiance. Un tel routeur non fiable peut permettre à un tiers de surveiller ou de modifier les communications entre le serveur et le client. ([[4|https://www.f5.com/labs/articles/threat-intelligence/academic-research-a-survey-of-email-attacks]])



### DDoS <br>

Les serveurs mail subissent également des attaques DDoS, plus particulièrement appelé ```Email bomb```. <br>
C'est une forme d'abys du net qui consiste à envoyer de gros volumes d'e-mails à une adresse pour déborder la boîte aux lettres, submerger le serveur où l'adresse e-mail est hébergée, ou peut encore être utilisé comme écran de fumée pour détourner l'attention d'e-mails importants indiquant une violation de la sécurité. ([[5|https://en.wikipedia.org/wiki/Email_bomb]])



## Contre-mesures possibles pour sécuriser le service MAIL

### Contre-mesure Spam <br>

 Solutions pour prévenir le ```spam``` :
> 1. La victime peut choisir de rester anonyme en ne répondant pas aux mails. Elle ne doit envoyer ni son adresse mail ni cliquer sur les liens. Elle peut aussi exiger un code de confirmation pour les messages envoyés en masse.
> 2. La protection anti-spam peut également commencer par un tri ou un filtre des messages réels et légitimes des spams. Il est tout à fait possible de signaler les messages reçus à ses supérieurs pour éviter les spammeurs. Les destinataires peuvent également filtrer les expéditeurs et créer une liste noire.
> 3. Et si certains optent pour un logiciel anti-spam, d’autres se suffisent à identifier et à condamner les spammeurs. D’autres encore préfèrent les webmails, plus sûrs que les messageries habituelles. ([[6|https://www.sekurigi.com/2020/05/comment-se-proteger-des-spams-et-mails-indesirables/]])

### Contre-mesure Phishing <br>

 Solutions pour prévenir le ```phishing``` :
> 1. Pour commencer, il faut toujours vérifier l’adresse de l’expéditeur. Elle ressemble mais n’imite pas à la perfection l’originale et mise sur un défaut d'attention de la part des personnes. ([[7|https://actus.sfr.fr/tech/internet/phishing-comment-se-proteger-contre-les-arnaques-par-mail-201906250034.html]])
> 2. Il faut également toujours bien lire le contenu du mail. Lorsqu’ils sont frauduleux, ils sont généralement truffés de fautes d’orthographe, de grammaire et de syntaxe, car ils souvent rédigés depuis l’étranger par des personnes qui ne maîtrisent pas la langue française. Avant de cliquer, il faut vérifier chacun des liens contenus dans le mail en passant sa souris par-dessus et s’assurer qu’ils renvoient bien vers un site officiel et pas un lien qui vous mène vers un contenu tout autre. ([[7|https://actus.sfr.fr/tech/internet/phishing-comment-se-proteger-contre-les-arnaques-par-mail-201906250034.html]])


### Contre-mesure POP3 et IMAP non cryptés <br>

 Solutions pour prévenir ```POP3 et IMAP non cryptés``` :
> Pour ce faire, on peut crypter l'authentification POP3 et IMAP, pour des raisons de confidentialité. <br>
SSLTLS est le moyen le plus connu et le plus simple de mettre en œuvre une authentification forte ; il est largement utilisé et considéré comme suffisamment fiable. ([[3|https://www.vircom.com/blog/top-10-tips-to-secure-your-email-server/]])



### Contre-mesure SMTP en clair <br>

Solutions pour prévenir ```SMTP en clair``` :
> Les serveurs exécutants SMTP sont renforcés par l'authentification (AUTH) pour vérifier et confirmer l'identité d'un expéditeur. <br>
Le protocole SMTP n'a pas été conçu à l'origine pour vérifier, crypter ou protéger d'une autre manière les courriers électroniques en transit. <br>
Toutefois, il existe des extensions spécifiques du protocole en plus de l'AUTH : STARTTLS (Transport Layer Security), Secure/Multipurpose Internet Mail Extensions (S/MIME) et Domain-based Message Authentication, Reporting and Conformance (DMARC), pour n'en citer que quelques-unes, qui remplissent des fonctions de protection, bien que facultatives, sur les serveurs des organisations. ([[4|https://www.f5.com/labs/articles/threat-intelligence/academic-research-a-survey-of-email-attacks]])

### Contre-mesure DDos <br>

Solutions pour prévenir le ```DDos``` :
> Pour ce faire, il est intéressant de limiter les connexions . <br>
Le nombre de connexions au serveur SMTP doit être limité. Ces paramètres dépendent des spécifications du matériel du serveur (mémoire, bande passante NIC, CPU, etc.) et de sa charge nominale par jour. Les principaux paramètres utilisés pour gérer les limites de connexion sont : le nombre total de connexions, le nombre total de connexions simultanées et le taux de connexion maximal. Pour maintenir des valeurs optimales pour ces paramètres, il peut être nécessaire de les affiner au fil du temps.
Cela pourrait être également très utile pour atténuer les _inondations de spam_. ([[3|https://www.vircom.com/blog/top-10-tips-to-secure-your-email-server/]])



### Eviter d'être un relais ouvert<br>

 Il est important de configurer soigneusement les options de relais de messagerie pour éviter d'être un ```relais ouvert```. <br>
Il faut que les paramètres du relais de messagerie soit configuré de manière très restrictive. Tous les serveurs de messagerie disposent d'une option permettant de spécifier les domaines ou les adresses IP pour lesquels le serveur de messagerie relaie le courrier. En d'autres termes, ce paramètre indique à qui le protocole SMTP doit transmettre le courrier. Une mauvaise configuration de cette option peut dès lors être nuisible, car les spammeurs peuvent utiliser le serveur de messagerie (et les ressources du réseau) comme une passerrelle pour spammer d'autres personnes. ([[3|https://www.vircom.com/blog/top-10-tips-to-secure-your-email-server/]]) <br><br>
Toujours en lien avec le SMTP, il est également possible de configurer une configuration sur celui-ci afin de contrôler l'accès des utilisateurs. <br>
L'authentification SMTP oblige les personnes qui utilisent le serveur à obtenir la permission d'envoyer du courrier en fournissant d'abord un om d'utilisateur et un mot de passe. <br>
Cela permet, encore une fois, d'éviter les relais ouverts et l'_utilisation abusive du serveur_. Si il est configuré de la bonne manière, seuls les comptes connus pourront utiliser le SMTP du serveur pour envoyer du courrier électronique. ([[3|https://www.vircom.com/blog/top-10-tips-to-secure-your-email-server/]])

### Reverse DNS <br>

Une autre solution afin de protéger son serveur mail est d'activer un ```Reverse DNS```, pour bloquer les faux expéditeurs. <br>
La plupart des systèmes de messagerie utilisent des recherches DNS pour vérifier l'existence du domaine de messagerie de l'expéditeur avant d'accepter un message. La recherche inversée est également une option intéressante pour lutter contre les _faux expéditeurs de courrier_. Une fois la recherche DNS inversée activée, le SMTP vérifie que l'adresse IP de l'expéditeur correspond à la fois au nom d'hôte et au nom de domaine qui ont été soumis par le client SMTP dans la commande EHLO/HELO. <br>
Cette fonction est très utile pour bloquer les messages qui échouent au test de correspondance des adresses. ([[3|https://www.vircom.com/blog/top-10-tips-to-secure-your-email-server/]])



### SPF <br>

De plus, il peut être intéressant d'activer ```SPF```, pour empêcher les sources usurpées. <br>
Sender Policy Framework (SPF) est une méthode utilisée pour empêcher les adresses d'expéditeur usurpées. De nos jours, presque tous les messages électroniques abusifs comportent de fausses adresses d'expéditeur. Le contrôle SPF garantit que le [[MTA|https://en.wikipedia.org/wiki/Message_transfer_agent]] d'envoi est autorisé à envoyer du courrier au nom du nom de domaine de l'expéditeur. Lorsque SPF est activé sur le serveur, l'enregistrement MX du serveur d'envoi (l'enregistrement DNS de l'échange de courrier) est validé avant que la transmission du message ait lieu. ([[3|https://www.vircom.com/blog/top-10-tips-to-secure-your-email-server/]])

### SURBL  <br>

 Il est également possible d'activer ```SURBL```, pour vérifier le contenu des messages. <br>
SURBL (Spam URI Real-time Block Lists) détecte les courriers électroniques indésirables en fonction des liens invalides ou malveillants contenus dans un message. Le fait de disposer d'un filtre SURBL permet de protéger les utilisateurs contre les _logiciels malveillants_ et les _attaques de phishing_. <br>
À l'heure actuelle, tous les serveurs de messagerie ne prennent pas en charge SURBL. Mais si le serveur de messagerie le prend en charge, son activation renforcera la sécurité du serveur, ainsi que celle de l'ensemble du réseau, puisque plus de 50 % des menaces pour la sécurité sur Internet proviennent du contenu des e-mails. ([[3|https://www.vircom.com/blog/top-10-tips-to-secure-your-email-server/]])

### Plusieurs enregistrements MX <br>

Et pour finir, un dernier conseil serait de disposer d'au moins ```2 enregistrements MX```, pour le basculement. <br>
Disposer d'une configuration de basculement est très important pour la disponibilité. Un seul enregistrement MX n'est jamais suffisant pour assurer un flux continu de courrier vers un domaine donné, c'est pourquoi il est fortement recommandé de configurer au moins 2 MX pour chaque domaine. Le premier est défini comme le primaire, et le secondaire est utilisé si le primaire tombe en panne pour une raison quelconque. Cette configuration s'effectue donc au niveau de la zone DNS. ([[3|https://www.vircom.com/blog/top-10-tips-to-secure-your-email-server/]])



## Justification et contre-mesures mises en place pour le service MAIL

#### SpamAssassin

Spam Assassin est un outil qui inspecte chaque message électronique entrant, en recherchant des critères permettant de déterminer s'il s'agit d'un message valide ou d'un message non sollicité (spam).
Spam Assassin attribue un certain score au message (mail) et ce score est ensuite comparé à une valeur définie par nous-mêmes afin de déterminer si l'e-mail est un spam ou non.

SpamAssassin utilise plusieurs critères pour déterminer si un message est un spam :

```
Inspection des en-têtes : les en-têtes des messages contiennent des informations importantes sur l'origine et les chemins intermédiaires qu'un message suit avant d'être reçu.
Analyse du message : Le corps et l'objet du message sont également évalués par SpamAssassin, qui effectue des recherches par mots-clés et autres critères habituellement observés dans le spam.
Listes noires : Il existe des listes qui exposent les serveurs de messagerie qui ont généré du spam (confirmé) dans les dernières heures/jours ("Open-Relays"), SpamAssassin consulte ces listes noires parmi lesquelles : http://www.mail-abuse.com, http://www.ordb.org, http://www.surbl.org et https://www.spamhaus.org.
```

Il est important d'indiqué que l'inspection des mails est effectuée sur le serveur avant que l'utilisateur ne télécharge son courrier, permettant ainsi un pré-tri des messages.

Pour démarrer le service anti-spam, il faut d'abord installer le paquet de SpamAssassin
> apt-get install -y spamassassin spamc

Puis, configurer le fichier spamassassin
```
# /etc/default/spamassassin

#Activation du filtre spam
ENABLED=1

# Options
OPTIONS="--create-prefs --max-children 5 --helper-home-dir --username spamd -H ${SAHOME} -s ${SAHOME}spamd.log"

# Pid file
PIDFILE="/var/run/spamd.pid"

# Dossier des logs de spamassin
SAHOME="/var/log/spamassassin/"

# Lors du démarrage, on l'active
CRON=1
```

Et le démarrer avec la commande ```service spamassassin start```
Après cette étape, nous allons modifier le fichier ```main.cf``` de postfix 
```
spamassassin unix -     n       n       -       -       pipe
        user=spamd argv=/usr/bin/spamc -f -e  
        /usr/sbin/sendmail -oi -f ${sender} ${recipient}
```
Suivi du redémarrage du service de postfix avec la commande ``service postfix restart``


![](https://github.com/indigoua2/ServicesRSX/blob/main/img/Captura%20de%20pantalla%202021-05-26%20a%20las%2010.31.32.png)

Comme vous pouvez le voir sur la figure ci-dessous, notre filtre anti-spam est bien deployé. On retrouve quelques informations intéressantes : 

#### Version de SpamAssassin

 > Le X-Spam-Checker-Version nous indique la version de SpamAssassin qui a évalué votre courriel. La version stable la plus récente est la 3.4.4.

#### X-Spam-Status

 > L'en-tête X-Spam-Status commence par vous dire carrément si le message est un spam ou non, puis il vous donne le score exact du spam (dans ce cas, -0,1), ainsi que le seuil de score par défaut pour le destinataire ("required=4.0"). Si le score d'un e-mail est supérieur au seuil, le destinataire le marquera comme spam.

L'en-tête X-Spam-Status vous donnera également une liste des tests qui ont été effectués, ce qui peut vous aider à diagnostiquer pourquoi un message peut être considéré comme du spam. Dans ce cas, voià certains tests effectués
```
DKIM_SIGNED,DKIM_VALIDE,DKIM_VALID_AU,FORGED_SPF_HELO...
```

Pour avoir plus d'informations sur les différents tests proposées par SpamAssassin : [Tests](https://spamassassin.apache.org/old/tests_3_3_x.html)
#### SPF

L'implémentation SPF est indispensable puis que c'est une méthode utilisée pour empêcher les adresses d'expéditeur usurpées. Il permet donc d'associer le domaine et l'adresse IP source.

Pour l'implémenter, il suffit de rajouter dans le fichier de zone un `RR de type TXT' comme celui-ci.

`@ IN TXT "v=spf1 ip4:135.125.101.200 ~all" `

Cette déclaration indique que seulement le serveur 135.125.101.200 peut envoyer des mails depuis ce domaine.
Il est possible de tester les `RR SPF` sur [MxToolBox](https://mxtoolbox.com/)

#### DMARC

DMARC permet à un domaine d'annoncer les mécanismes utilisés pour l'authentification. Il y a 3 résultats possibles avec DMARC : Approuve, Quarantine ou Rejet.

`_dmarc TXT ( "v=DMARC1;p=quarantine;sp=quarantine;pct=100;adkim=r;aspf=r;fo=1;ri=86400;rua=mailto:dmarc@l2-1.ephec-ti.be;ruf=mailto:dmarc@l2-1.ephec-ti.be;rf=afrf" )`

DMARC fournit également un moyen pour les destinataires de rendre compte à l'émetteur du message qu'il a réussi ou échoué l'évaluation DMARC.
Il est possible de tester les `RR` de DMARC sur [MxToolBox](https://mxtoolbox.com/)

Puis, il faut bien installer `opendmarc` sur Postfix avec la commande `apt-get install opendmarc`

L'étape suivante consiste à modifier le fichier `opendmarc.conf` avec les information suivantes 
```
AuthservID mail.example.com   
Syslog true
TrustedAuthservIDs mail.example.com
UMask 0007
IgnoreHosts /etc/opendmarc/ignore.hosts
PidFile /var/opendmarc.pid 
RejectFailures false
```

Voici quelques explications : 
```
AuthservID: Hostname du serveur
RejectFailures: True veut dire que chaque message qui ne passe pas la vérification DMARC seront directement rejetés.
Syslog: Activation des logs
TrustedAuthservIDs: ces AuthservIDs sont considérés comme nécessitant la validation DMARC. Utile lorsque plusieurs serveurs MX sont présents et qu’ils n’ont pas tous besoin d’être validés par DMARC.
IgnoreHosts: chemin du fichier d’exclusion.
HistoryFile: chemin du fichier d’historique. Nécessaire pour envoyer des rapports à d’autres organisations.
```
Il suffirait de redémarrer le service ```service opendmarc start```
#### DKIM

Avec DKIM, le principe consiste à ajouter une signature cryptographique à tous les mails sortants afin de garantir l'authentification du domaine et garantir l'intégrité du message.

D'abord il installer `OpenDKIM`.

Puis, il suffit d'aller dans le fichier `opendkim.conf` et modifier / ajouter les lignes suivantes : 
```
AutoRestart             Yes
UMask                   007
Syslog                  yes
SyslogSuccess           Yes
LogWhy                  Yes

ExternalIgnoreList      refile:/etc/opendkim/TrustedHosts
InternalHosts           refile:/etc/opendkim/TrustedHosts
KeyTable                refile:/etc/opendkim/KeyTable
SigningTable            refile:/etc/opendkim/SigningTable

PidFile                 /var/run/opendkim/opendkim.pid
SignatureAlgorithm      rsa-sha256

UserID                  opendkim:opendkim
```

Voilà une petite explication sur les différents éléments de ci-dessous:

```
AutoRestart: Si le filtre ne fonctionne plus, il rédémarre
UMask: Indique les permissions des utilisateur/groupe.
Syslog : Activation des log 
ExternalIgnoreList: La liste des hôtes par lequel les mails peuvent être reçu sans devoir passer les filtres
InternalHosts: La liste des hôtes qu'il ne faut pas vérifier. La siganture se réalise sans verification
KeyTable: Tables de clés de signatures.
```

Une fois cette étape est réalisée, il faut éditer le fichier TrustedHosts avec les éléments ci dessous : 
```
127.0.0.1
localhost
*.l2-1.ephec-ti.be
```

Également à faire pour la KeyTable afin d'indiquer quelle clé doit être utilisée pour notre domaine.
```
mail._domainkey.l2-1.ephec-ti.be l2-1.ephec-ti.be:mail:/etc/opendkim/keys/wt1.ephec-ti.be/mail.private

```
Et finalement, la SigningTable qui nous permet de faire la liaison de chaque addresse mail vers le domaine correspondant
```
*@l2-1.ephec-ti.be mail._domainkey.l2-1.ephec-ti.be
```
Après toutes ses étapes, il suffit alors de générer la paire de clés en utilisant la commande suivante ```opendkim-genkey -s mail -d l2-1.ephec-ti.be```
Cette étape va créer la clé publique qu'il faut aller ajouter au niveau du fichier de zone comme suit : 
```
mail._domainkey IN      TXT     ( "v=DKIM1; k=rsa; "
          "p=CléPublique" )  ; ----- DKIM key mail for l2-1.ephec-ti.be
```

Maintenant, il suffit de redémarrer le service postfix.

<h6>Toutes les sources utiles à l'analyse de la sécurisation du service mail peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-Mail#analyse-s%C3%A9curit%C3%A9]].</h6>