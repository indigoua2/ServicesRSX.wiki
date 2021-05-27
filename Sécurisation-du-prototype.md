# Etat de sécurité

- [X] Aucun secret n'est publié sur GitHub (mots de passe, clés, ...)
- [X] Tous les VPS ont l’authentification par clé sur un utilisateur non privilégié
- [X] Tous les VPS ont un accès par clé pour vvandens + avec PWD
- [X] Tous les VPS refusent l’accès SSH en root
- [X] Fail2Ban est installé et les règles sont correctes
- [X] Seuls les ports correspondant aux services demandés sont ouverts (nmap)
- [X] Un firewall est mis en place et sa configuration est correcte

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
Pour l'installation il suffit de télécharger le [script fail2ban](https://github.com/indigoua2/ServicesRSX/blob/main/Scripts/f2b.sh) et ensuite d'utiliser la commande ``` sudo ./f2b.sh ``` pour exécuter le script, l'installation est alors finie. Des descriptions dans le script sont indiquées afin de mieux comprendre l'exécution de celui-ci, voici les différentes étapes :
1. Installation de Fail2ban
2. Activation
3. Vérification des statuts (affiche les prisons)

```
#CONFIGURATION F2B
printf "\033[1;31mInstallation de fail2ban\033[0m"
printf "\n"
sudo apt-get install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sleep 1

printf "\033[1;34mExecution de fail2ban\033[0m"
printf "\n"
sudo systemctl enable fail2ban
sudo systemctl start fail2ban

printf "\033[1;32mVérification du status\033[0m"
printf "\n"
sudo fail2ban-client status
```

#### Configuration des jails[*](https://wiki.debian-fr.xyz/Fail2ban#jail.local)
Le fichier `jail.local` permet de configurer les règles des prisons. Afin de rajouter la protection d'un service il suffit d'ajouter la configuration dans ce fichier sous la section 'JAILS' : 
```
#
# JAILS
#

[postfix]
# To use another modes set filter parameter "mode" in jail.local:
mode    = more
port    = smtp,465,submission
logpath = %(postfix_log)s
backend = %(postfix_backend)s
```
Pour voir les statuts de fail2ban il suffit d'utiliser cette commande : `sudo fail2ban-client status `.

### UFW
Pour l'installation il suffit de télécharger le [script ufw](https://github.com/indigoua2/ServicesRSX/blob/main/Scripts/ufw.sh) et ensuite d'utiliser la commande ``` sudo ./ufw.sh ``` pour exécuter le script, l'installation est alors finie. Des descriptions dans le script sont indiquées afin de mieux comprendre l'exécution de celui-ci, voici les différentes étapes :
1. Installation d'UFW
2. Configuration (autorisation du trafic sortant, refus du trafic entrant)
3. Autoriser les différents ports utilisés (si tous les ports sont autorisés il y aura une plus grande vulnérabilité) : IMAP, SMTP, DNS, SSH, HTTPS, 
4. Refus de l'_http_
5. Activation d'UFW
6. Affichage du statut (actif ou inactif)
```
# CONFIGURATION UFW
printf "Installation ufw\033[1;31m"
printf "\n"
sudo apt-get install ufw // Installation
sudo ufw status // Vérification configuration du pare-feu
sudo ufw default deny incoming
sudo ufw default allow outgoing // Autoriser le trafic sortant suivant les règles par défaut
printf "Finalisation étapes de base\033[1;31m"
printf "\n"
printf "\n"

printf "Permission des ports\033[1;34m" // Autorisations des connexions entrantes
printf "\n"
sudo ufw allow 22
printf "SSH\033[1;32m"
printf "\n"
sudo ufw allow 443
printf "HTTPS\033[1;32m"
printf "\n"
sudo ufw allow 53
printf "DNS TCP et UDP\033[1;32m"
printf "\n"
sudo ufw allow 25
printf "SMTP\033[1;32m"
printf "\n"
sudo ufw allow 143
printf "IMAP2\033[1;32m"
printf "\n"
sudo ufw allow 220
printf "IMAP3\033[1;32m"
printf "\n"
sudo ufw allow 993
printf "IMAPS\033[1;32m"
printf "\n"

sleep 1
printf "Installation faite\033[1;32m"
printf "\n"

printf "Interdiction de HTTP\033[1;31m"
printf "\n"
sudo ufw deny http

sleep 1

printf "Autorisation du UFW"
printf "\n"
sudo ufw enable // Autorisation ufw

printf "Affichage du status UFW\033[1;36m"
printf "\n"
sudo ufw status
```

### Refus de l'accès SSH en root[*](https://www.ionos.fr/assistance/serveurs-et-cloud/premiers-pas/informations-importantes-sur-la-securite-de-votre-serveur/desactiver-la-connexion-root-ssh/)

Pour faire ceci il suffit d'éditer le fichier `/etc/ssh/sshd_config` comme ceci : 
```
 PermitRootLogin no
```

### Ports ouverts (nmap)
Comme cité plus tôt, si tous les ports sont autorisés il y aura une plus grande vulnérabilité sur nos vps, c'est pourquoi grâce à ufw nous avons limité l'ouverture des ports à ceux qui nous étaient nécessaires : 
![](https://github.com/indigoua2/ServicesRSX/blob/main/img/NMAP.png)

### Authentification sur les VPS 
L'authentification sur les VPS se fait via une passphrase et une clé SSH, un mot de passe a également été mis en place pour l'utilisation de `sudo`.