
# Configuration

## Etat de fonctionnement

Toutes les fonctionnalités ont été configurées (cfr [[étapes|https://github.com/indigoua2/ServicesRSX/wiki/Analyse-du-service-DNS]]).
# Configuration



### Fonctionnalités qui fonctionnent :

<details>
<summary>Voir plus</summary>

- [X] Créer un container docker pour héberger le service et donc implémenter les informations nécessaires (dockercompose, dockerfile, ...)
- [X] Installer Bind9
- [X] Implémenter Bind9 en tant que SOA externe 
    - [X] Adapter les fichiers de configuration pour accueillir les nouvelles zones et répondre aux requêtes adéquates
    - [X] Fichier de zone 
        - [X] RR NS
        - [X] RR des sites web publics
        - [X] RR MX (pour le mail)
        - [X] RR SRV (pour le VoIP)

- [X] Configurer la délégation au niveau de la zone parent en envoyant les informations nécessaires au professeur (NS du SOA + gluerecord)
- [X] Le NS est joignable sur le port 53 (TCP/UDP)
- [X] Le NS répond aux requêtes DNS sur la zone l2-1
- [X] Le NS ne répond pas aux requêtes DNS pour d’autres zones
- [ ] Le DNS fonctionne aussi en IPv6

> L'implémentation du IPv6 se fera ultérieurement

</details>



## Fichiers de configuration

### Organisation des fichiers
Les fichiers de configuration pour ce service se trouvent dans les répertoires [DMZ](https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ).

Ils sont organisés de la manière suivante : 
* Les fichiers de configuration du **_SOA-EXTERNE_** se retrouvent dans le répertoire **_DMZ_**.
   1. Le fichier **named.conf** qui contient la configuration générale ainsi que les différentes zones correspondantes au *SOA EXTERNE*.
   2. Le fichier des zone pour la zone EXTERNE.

### Fichiers pour le SOA-EXTERNE

<details>
<summary>Voir plus</summary>

Le SOA-INTERNE contient d'abord un premier fichier `named.conf`. Celui-ci contient un certain nombre de directives permettant de définir des options de configuration globales pour le serveur. Ce fichier permet également de déclarer les nouvelles zones pour lesquelles le serveur fait autorité. Il faut donc y ajouter/modifier les lignes suivantes ;


```shell	
options {
    directory "/var/cache/bind";

    listen-on-v6 { none; };  //Spécifie l'adresse IPv6 sur laquelle écouter, ici aucune
    listen-on { any;}; //Spécifie quels clients sont autorisés à demander des informations sur une zone. Par défaut, toutes les demandes d'information sont autorisées.

    dnssec-validation auto;
    allow-query  {any;}; // Par défaut, tous les hôtes sont autorisés à effectuer des requêtes.

    allow-transfer { none; }; 

    pid-file "/var/run/named/named.pid"; //Spécifie l'emplacement du fichier PID créé par named.

    allow-recursion { none; }; // Elle s'applique aux requêtes récursives. 
    recursion no;
};

// ZONE EXTERNE
zone "l2-1.ephec-ti.be"{
        type master;
        file "/etc/bind/l2-1.ephec-ti.be";
};


        
```


### Fichiers de zones
Nous avons crée le fichier de zone `l2-1.ephec-ti.be`.


```shell
$ORIGIN l2-1.ephec-ti.be.
$TTL 86400
@               IN     SOA      ns.l2-1.ephec-ti.be.     l2-1.ephec-ti.be. (
                               	1 ; serial
                                3600      ; refresh after 6 hours
                                600       ; retry after 1 hour
                                86400     ; expire after 1 week
                                86400)    ; minimum TTL of 1 day
	IN     NS              ns.l2-1.ephec-ti.be.
ns      IN      A              135.125.101.200

	IN	MX	10	mail
; WEB
b2b     IN      A              135.125.101.200
www	IN      A              135.125.101.200

; MAIL
mail	IN	A	       135.125.101.200
smtp	IN	CNAME	       mail

; VOIP
sip	IN      A              135.125.101.200
_sip._tcp 	SRV     0       0       5060        sip
_sip._udp	SRV     0       0       5060        sip
``` 


***


Après avoir créé / modifié tous ces fichiers, il est maintenant possible de lancer le service bind en mode soa grâce à la commande suivante :

```shell
bind# named -c /etc/bind/named.conf -g
```
</details>





