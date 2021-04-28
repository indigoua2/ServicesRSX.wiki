# Analyse de sécurité

## Identification des risques pour le service MAIL

Il existe une infinité d'attaques dangereuses pour les services web. Vous retrouverez ci-dessus quelques unes de ces attaques.
<br>

<details> 
<summary>&emsp; Vol d'identité</summary> <br>

</details>

<details> 
<summary>&emsp; Attaques de phishing (- Virus)</summary> <br>

> Le ```phishing``` est l'un des vecteurs d'attaque qui se développe le plus rapidement. <br>	
Le hameçonnage désigne toute tentative visant à tromper quelqu'un par e-mail. Les objectifs sont vastes : essayer d'extorquer de l'argent aux gens, récupérer des informations sensibles, voire télécharger involontairement un malware. Les auteurs de ces attaques feront appel aux mensonges, à la tromperie, à la contrefaçon, voire à la manipulation pour parvenir à leurs fins. Pour cette raison, le hameçonnage est également appelé ingénierie sociale : un type d'attaque qui se base sur la vulnérabilité humaine et non sur un défaut matériel ou logiciel pour fonctionner. (c)
>
</details>

<details> 
<summary>&emsp; Spam</summary> <br>

> Le spam est la forme la plus connue d'attaque par courrier électronique.  <br>
Il est vrai, dans une certaine mesure, que certains de ces courriels sont réellement inoffensifs du point de vue de l'utilisateur final.  <br>
Toutefois, avec le bon type d'attaque planifiée, le spamming peut s'avérer fatal pour les entreprises, voire pour les utilisateurs. Si un pirate parvient à prendre le contrôle de la messagerie d'une organisation, il peut envoyer des courriels non sollicités à un nombre encore plus important de personnes. <br>
Pire encore, puisque les courriels sont envoyés à partir d'adresses légitimes, les pirates pourraient profiter de la situation et envoyer des courriels avec une attaque de phishing ou en y joignant un virus, infectant ainsi un grand nombre d'utilisateurs simultanément. (a)
> 
</details>

<details> 
<summary>&emsp; Attaques de récupération d'e-mails</summary> <br>

> Les deux principaux protocoles associés à la récupération des e-mails sont le Post Office Protocol 3 (POP3) et l'Internet Message Access Protocol (IMAP). Ces deux protocoles se connectent à un serveur de courrier électronique pour télécharger les nouveaux messages par le biais d'une connexion TCP/IP.  <br> <br>
L'un des principaux défauts d'IMAP et de POP3 est le processus de connexion qui permet à l'utilisateur de se connecter par des voies non cryptées, ce qui fait que les informations d'identification sont envoyées en clair sur le réseau. Les récents outils de piratage exposés par les Shadow Brokers au début de l'année fournissent des techniques pour prendre le contrôle du Wi-Fi d'un hôtel et, une fois le contrôle établi, l'attaquant peut collecter les informations d'identification de l'utilisateur sans même que celui-ci ait à saisir les données lorsqu'il se connecte au réseau de l'hôtel.  <br> <br>
Il existe des attaques transmises par le réseau contre les services d'écoute IMAP et POP3, comme l'exploit "EMPHASISMINE" du serveur Domino d'IBM, qui permet un accès privilégié pour exécuter du code sur le serveur Domino9. (b)
> 
</details>


<details> 
<summary>&emsp; Attaques de chiffrement du transport du courrier électronique</summary> <br>

> Les serveurs et les clients SMTP communiquent normalement en clair sur Internet. Dans de nombreux cas, cette communication passe par un ou plusieurs routeurs qui ne sont pas contrôlés ou auxquels aucune des parties ne fait confiance. Un tel routeur non fiable peut permettre à un tiers de surveiller ou de modifier les communications entre le serveur et le client. Transport Layer Security (TLS) est un protocole de cryptage utilisé pour chiffrer les sessions.  <br> <br>
Lorsque les serveurs de messagerie négocient la suite de chiffres, une attaque de type "man-in-the-middle" (MITM) peut être exploitée contre cette négociation. Par exemple, le serveur de destination déclarera qu'il prend en charge le cryptage 256 bits. Pendant ce temps, le MITM ne transmettra pas cette information au serveur client. De même, le MITM transmettra au serveur de destination qu'il prend en charge son cryptage de haut niveau, alors que ce n'est pas vrai. Donc, essentiellement, nous avons un tunnel faussement crypté du côté de la destination, sans suite de chiffrement sécurisée du côté de la source. L'e-mail est alors transmis en clair. (b)
> 
</details>

<details> 
<summary>&emsp; Courriel frauduleux</summary> <br>

> Il existe de nombreux outils différents pour créer des courriels frauduleux. Les attaquants peuvent usurper des adresses électroniques légitimes de plusieurs façons. Un usage courant des courriels frauduleux est d'amener le destinataire du courriel à cliquer sur un lien malveillant, à exécuter un fichier malveillant (ou une macro), à suivre des instructions frauduleuses (effectuer un virement bancaire, ajouter un fournisseur pour paiement) ou à donner des informations confidentielles (PII, secrets commerciaux, informations comptables, nom d'utilisateur, mots de passe). (b)  <br> <br>
L'un des courriels frauduleux les plus courants et les plus faciles à exécuter consiste à utiliser un serveur SMTP SendMail et à le configurer de manière à usurper le nom de domaine de la cible. En utilisant cette méthode, vous pouvez envoyer un courriel à un employé du service des comptes fournisseurs en usurpant l'adresse électronique du PDG et lui demander de contourner les procédures normales pour payer immédiatement une facture par virement bancaire. (b)
> 
</details>



## Contre-mesures possibles pour sécuriser le service MAIL

<details> 
<summary>&emsp; Attaques de phishing (- Virus)</summary> <br>

> 1. Pour commencer, il faut toujours vérifier l’adresse de l’expéditeur. Elle ressemble mais n’imite pas à la perfection l’originale et mise sur un défaut d'attention de la part des personnes. (d)
> 2. Il faut également toujours bien lire le contenu du mail. Lorsqu’ils sont frauduleux, ils sont généralement truffés de fautes d’orthographe, de grammaire et de syntaxe, car ils souvent rédigés depuis l’étranger par des personnes qui ne maîtrisent pas la langue française. Avant de cliquer, il faut vérifier chacun des liens contenus dans le mail en passant sa souris par-dessus et s’assurer qu’ils renvoient bien vers un site officiel et pas un lien qui vous mène vers un contenu tout autre. (d)
> 
</details>


<details>
<summary>&emsp; Spam</summary> <br>

> 1. La victime peut choisir de rester anonyme en ne répondant pas aux mails. Elle ne doit envoyer ni son adresse mail ni cliquer sur les liens. Elle peut aussi exiger un code de confirmation pour les messages envoyés en masse.
> 2. La protection anti-spam peut également commencer par un tri ou un filtre des messages réels et légitimes des spams. Il est tout à fait possible de signaler les messages reçus à ses supérieurs pour éviter les spammeurs. Les destinataires peuvent également filtrer les expéditeurs et créer une liste noire.
> 3. Et si certains optent pour un logiciel anti-spam, d’autres se suffisent à identifier et à condamner les spammeurs. D’autres encore préfèrent les webmails, plus sûrs que les messageries habituelles. (f)
> 
</details>


<details> 
<summary>&emsp; Attaques des services de courrier électronique (SMTP)</summary> <br>

> Le protocole responsable de la transmission ou de l'envoi de courrier électronique est le Simple Mail Transfer Protocol (SMTP). Les serveurs exécutant SMTP sont renforcés par l'authentification (AUTH) pour vérifier et confirmer l'identité d'un expéditeur. Le protocole SMTP n'a pas été conçu à l'origine pour vérifier, crypter ou protéger d'une autre manière les courriers électroniques en transit. Toutefois, il existe des extensions spécifiques du protocole en plus de l'AUTH : STARTTLS (Transport Layer Security), Secure/Multipurpose Internet Mail Extensions (S/MIME) et Domain-based Message Authentication, Reporting and Conformance (DMARC), pour n'en citer que quelques-unes, qui remplissent des fonctions de protection, bien que facultatives, sur les serveurs des organisations. En outre, certaines organisations utilisent leurs propres protocoles propriétaires sur leurs réseaux internes et/ou peuvent ne pas utiliser les protocoles susmentionnés. (b)
> 
</details>



(a) https://www.cloudsecuretech.com/types-of-email-attacks-and-the-damage-they-can-cause/
(b) https://www.f5.com/labs/articles/threat-intelligence/academic-research-a-survey-of-email-attacks
(c) https://www.avg.com/fr/signal/what-is-phishing
(d) https://actus.sfr.fr/tech/internet/phishing-comment-se-proteger-contre-les-arnaques-par-mail-201906250034.html
(e) https://www.intrinsec.com/bonnes-pratiques-phishing/?cn-reloaded=1
(f) https://www.sekurigi.com/2020/05/comment-se-proteger-des-spams-et-mails-indesirables/



## Justification et contre-mesures mises en place pour le service MAIL


<h6>Toutes les sources utiles à l'analyse de la sécurisation du service web peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-Mail]].</h6>