# Analyse de sécurité

## Identification des risques

## Contre-mesures possibles pour sécuriser le service

### Fail2ban
Fail2ban est une application qui analyse les logs des différents services. Fail2ban va chercher des tentatives répétées de connexions infructueuses dans les fichiers journaux et procéder à un bannissement en ajoutant une règle au pare-feu en bannissant l'IP de la source. 

### UFW
L'ufw fournit un moyen de créer un pare-feu basé sur un hôte IPv4 ou IPv6. Avec ufw, nous allons autoriser les connexions grâce aux numéros de port des différents protocoles et interdire le protocole HTTP.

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
3. Autoriser les différents ports
4. Refus de l'_http_
5. Activation d'UFW
6. Affichage du statut (actif ou inactif)
