# Analyse de sécurité

## Identification des risques

On retrouve plusieurs attaques contre les serveurs DNS : 

Les attaques de type **'Man in the Middle'**. Dans ces types d'attaques, les pirates manipulent les entrées du cache d'un serveur DNS afin de les persuader de répondre aux demandes avec de fausses adresses de destination. 

 
Le **DNS ID spoofing** consiste à récupérer le numéro d’identification d’une requête DNS soit en écoutant le réseau ou en utilisant une faille sur le serveur permettant la prédiction de ce numéro. Avec ce numéro, l’usurpateur va répondre à la requête du client DNS en faussant la réponse. Cela causera le fait que le client utilisera l’IP du pirate.

  > Ursupation DNS

Le **DNS Poisoning** consiste à forcer un serveur DNS à mettre en cache des records malfaisants. Anciennement, il n'y avait pas de vérification du lien entre requête et réponse ce qui permettait une attaque 'facile'. Actuellement il y a cette vérification nécéssaire mais il y a encore la possibilité de forcer des utilisateurs à effectuer la requête (lien dans un mail) ou de deviner l'identifiant de celle-ci.

  > Empoisonnement DNS

Le **déni de service** consiste à inonder le serveur de requêtes afin de le rendre inefficace. En d'autres mots, il surcharge le serveur l'empêchant de répondre aux requêtes et, de ce fait, les utilisateurs ne pourront l'utiliser. 
 
## Contre-mesures possibles pour sécuriser le service 

La sécurisation d’un serveur DNS, passe essentiellement par le paramétrage des restrictions/autorisations des requêtes client, concernant le transfert de zone. Ceci nous évitera d'avoir des requêtes de n'importe quel client venant de n'importe quel réseau. 

Afin d'empêcher un pirate d'obtenir des informations sur notre version de Bind et en connaître les failles, il est nécessaire de masquer celle-ci.

Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones.
La sécurisation du DNS utilisant DNSSEC, qui est une signature électronique qui authentifie la source des réponses.

   > Prévention du cache poisoning

## Justification et contre-mesures mises en place

Nous avons donc mis en place l'autorisation des requêtes venant d'une liste de réseaux/sous-réseaux afin de n'accepter que les requêtes propres à l'entreprise. Nous devons donc modifier le fichier **named.conf.options** avec la commande : 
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
 
 
_Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones. On modifie également le fichier **named.conf.options** :_
``` 
allow-transfer { none; };
```