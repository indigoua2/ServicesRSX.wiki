# Analyse de sécurité

## Identification des risques
Beaucoup de risques ou de failles peuvent survenir sur un VPS, on retrouve notamment l'accès à l'*utilisateur root* qui peut causer des dommages, les attaques par injection SQL où le hacker va utiliser le code de l'application web pour accéder à la base de données du serveur[*](https://www.digitalconnectmag.com/common-vps-server-security-vulnerabilities/), les *intrusions* dans le VPS, les attaques par *force brute* (tester des combinaisons afin de trouver un mot de passe/clé), ...

## Contre-mesures possibles pour sécuriser le service

### Modifier le port par défaut SSH 
Le port par défaut SSH est 22, il est utilisé pour établir une connexion. Pour réduire le nombre d'attaque par force brute il est préférable de changer ce numéro de port par un autre numéro entre 1024 et 65536.[*](https://www.ionos.fr/assistance/serveurs-et-cloud/premiers-pas/informations-importantes-sur-la-securite-de-votre-serveur/modifier-le-port-ssh/)

### Désactivation de l'accès via l'utilisateur _root_
L'utilisateur par défaut des systèmes Linux est l'utilisateur root, il possède le plus d'autorisations dur le système. Si cet utilisateur est peut être accédé facilement, des opérations définitives et dangereuses peuvent être effectuées.
Il est donc conseillé de désactiver l'accès à cet utilisateur root grâce à SSH.[*](https://docs.ovh.com/fr/vps/conseils-securisation-vps/)

### Fail2ban
Fail2ban est une application qui analyse les logs des différents services. Fail2ban va chercher des tentatives répétées de connexions infructueuses dans les fichiers journaux et procéder à un bannissement en ajoutant une règle au pare-feu en bannissant l'IP de la source.[*](https://docs.ovh.com/fr/vps/conseils-securisation-vps/)

### UFW
UFW fournit un moyen de créer un pare-feu basé sur un hôte IPv4 ou IPv6. Avec UFW, nous allons autoriser les connexions grâce aux numéros de port des différents protocoles et interdire le protocole HTTP.[*](https://doc.ubuntu-fr.org/ufw)

## Justification et contre-mesures mises en place

Afin de sécuriser nos 3 VPS et empêcher toute intrusion, nous y avons installé **fail2ban** et **ufw**. 
Nous avons décidé, pour faciliter la tâche, de créer un script shell que nous exécuterons par la suite.

### Fail2Ban
Pour l'installation il suffit de télécharger le [script fail2ban](https://github.com/clementinesacre/AdminReseauxII/blob/main/Scripts/f2b.sh) et ensuite d'utiliser la commande ``` sudo ./f2b.sh ``` pour exécuter le script, l'installation est alors finie. Des descriptions dans le script sont indiquées afin de mieux comprendre l'exécution de celui-ci, voici les différentes étapes :
1. Installation de Fail2ban
2. Activation
3. Vérification des statuts (affiche les prisons)

### UFW
Pour l'installation il suffit de télécharger le [script ufw](https://github.com/clementinesacre/AdminReseauxII/blob/main/Scripts/ufw.sh) et ensuite d'utiliser la commande ``` sudo ./ufw.sh ``` pour exécuter le script, l'installation est alors finie. Des descriptions dans le script sont indiquées afin de mieux comprendre l'exécution de celui-ci, voici les différentes étapes :
1. Installation d'UFW
2. Configuration (autorisation du trafic sortant, refus du trafic entrant)
3. Autoriser les différents ports utilisés (si tous les ports sont autorisés il y aura une plus grande vulnérabilité)
4. Refus de l'_http_
5. Activation d'UFW
6. Affichage du statut (actif ou inactif)
