# Analyse de sécurité

## Identification des risques

On retrouve plusieurs attaques contre les serveurs DNS : le **DNS ID spoofing** (usurpation DNS), **le DNS cache poisoning** (empoisonnement du cache) et les **déni de service** (DoS).[*](https://www.it-connect.fr/chapitres/dns-et-securite-quels-sont-les-risques/)
 
Le **spoofing** consiste à récupérer le numéro d’identification d’une requête DNS soit en écoutant le réseau ou en utilisant une faille sur le serveur permettant la prédiction de ce numéro. Avec ce numéro, l’usurpateur va répondre à la requête du client DNS en faussant la réponse. Cela causera le fait que le client utilisera l’IP du pirate.[*](https://www.securiteinfo.com/attaques/hacking/dnsspoofing.shtml)
 
Le **cache poisoning** est le fait de faire croire à un serveur DNS qu’il reçoit une réponse valide à une requête qu’il effectue, alors qu’elle est frauduleuse. Cette attaque permet notamment la redirection d’un utilisateur vers un faux site ou une application malveillante.[*](https://www.futura-sciences.com/tech/definitions/informatique-cache-poisoning-2103/)

Le **déni de service** consiste à inonder le serveur de requêtes afin de le rendre inefficace. De ce fait, les autres utilisateurs ne pourront l'utiliser. 
 
## Contre-mesures possibles pour sécuriser le service 

La sécurisation d’un serveur DNS, passe essentiellement par le paramétrage des restrictions/autorisations des requêtes client. Ceci nous évitera d'avoir des requêtes de n'importe quel client venant de n'importe quel réseau. 

Afin d'empêcher un pirate d'obtenir des informations sur notre version de Bind et en connaître les failles, il est nécessaire de masquer celle-ci.

Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones.

Afin d'éviter le cache poisoning, l'utilisation de **DNSSEC** est nécessaire. Ce service va sécuriser l'authenticité des réponses DNS. Lorsque le navigateur envoie une requête, celle-ci revient avec une clef d'authentification qui atteste que l'IP renvoyée est la bonne. C'est une signature cryptographique des enregistrement DNS.[*](https://www.ovh.com/fr/domaines/service_dnssec.xml) L'utilisateur aura alors la certitude qu'il accède au bon site lorsqu'il reçoit une IP validée par DNSSEC.

## Justification et contre-mesures mises en place

Nous avons choisi de cacher la version de Bind afin d'empêcher les éventuels pirates à trouver les failles. Pour connaître la version de Bind, il faut utiliser la commande ```named -v```. Il suffira de modifier également le fichier **named.conf.options** avec la commande : 
```
version "Inconnu";
```
 
Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones. On modifie également le fichier **named.conf.options** :
``` 
allow-transfer { none; };
```
Comme indiqué plus haut, l'utilisation de **DNSSEC** est nécessaire afin d'empêcher le cache poisoning et de protéger les données DNS. Nous retrouvons donc dans le fichier **named.conf** la mise en place de DNSSEC avec les lignes, il faut savoir que le paramètre auto fait que DNSsec utilisera les clés intégrées de Bind : 
```
dnssec-enable yes;
dnssec-validation auto;
```
Il faut ensuite générer des clés qui permettrons de signer la zone, ces deux commandes vont créer 4 clés : 
```
dnssec-keygen -a RSASHA256 -b 2048 -f KSK l2-1.ephec-ti.be
dnssec-keygen -a RSASHA256 -b 1280 l2-1.ephec-ti.be
```
Ces 4 clés vont devoir être ajoutées au fichier de zone comme ceci : 
```
$INCLUDE <clé1>
$INCLUDE <clé2>
$INCLUDE <clé3>
$INCLUDE <clé4>
```
On signe la zone : `dnssec-signzone -o l2-1.ephec-ti.be -N INCREMENT -t -k l2-1.ephec-ti.be.ksk.key db.l2-1.ephec-ti.be l2-1.ephec-ti.be.zsk.key`
 
Il suffit ensuite de redémarrer le container, la zone est signée.
![](https://github.com/indigoua2/ServicesRSX/blob/main/img/DNSSEC.png)