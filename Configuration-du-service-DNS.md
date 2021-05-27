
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
- [X] Le DNS fonctionne aussi en IPv6

> L'implémentation du IPv6 se fera ultérieurement

</details>



## Fichiers de configuration

Important : Nous avons transmis le Glue Record au NS parent
```shell
l2-1   IN  NS  ns.l2-1.ephec-ti.be.

ns.l2-1.ephecti.be.  IN  A  135.125.101.200	
```	

### Organisation des fichiers
Les fichiers de configuration pour ce service se trouvent dans les répertoires [DMZ](https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ).

Ils sont organisés de la manière suivante : 
* Les fichiers de configuration du **_SOA-EXTERNE_** se retrouvent dans le répertoire **_DMZ_**.
   1. Le fichier **named.conf** qui contient la configuration générale ainsi que la zone correspondantes au *SOA EXTERNE*.
   2. Le fichier des zone pour la zone EXTERNE.

### Fichiers pour le SOA-EXTERNE


<details>
<summary>Voir plus</summary>

Le SOA-EXTERNE contient d'abord un premier fichier `named.conf`. Celui-ci contient un certain nombre de directives permettant de définir des options de configuration globales pour le serveur. Ce fichier permet également de déclarer les nouvelles zones pour lesquelles le serveur fait autorité. Il faut donc y ajouter/modifier les lignes suivantes ;


```shell	
options {
    directory "/var/cache/bind";

    listen-on-v6 { none; }; #Le serveur n'écoute pas les requêtes depuis n'importe quelle interface en IPv6

    listen-on { any;}; #Le serveur écoute les requêtes depuis toutes les interfaces 

    dnssec-validation auto;
    allow-query  {any;}; #Autorise les requêtes depuis n'importe quelle interface

    allow-recursion { none; }; 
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
@               IN     SOA      ns.l2-1.ephec-ti.be.     contact.l2-1.ephec-ti.be. (
                               	2001062501 ; serial
                                21600      ; refresh after 6 hours
                                3600       ; retry after 1 hour
                                1209600     ; expire after 1 week
                                86400)    ; minimum TTL of 1 day
	IN     NS              ns.l2-1.ephec-ti.be.
ns      IN      A              135.125.101.200

	IN	MX	10	mail ; Voir explication MAIL juste en-dessous
; RR pour service WEB
b2b     IN      A              135.125.101.200
www	IN      A              135.125.101.200

; RR pour service MAIL
mail	IN	A	       135.125.101.200
smtp	IN	CNAME	       mail

; RR pour service VOIP
sip	IN      A              135.125.101.200
_sip._tcp 	SRV     0       0       5060        sip
_sip._udp	SRV     0       0       5060        sip
``` 

Comme il est indiqué précédemment, nous avons plusieurs Ressource Records, un par service.
Pour la plupart d'entre, le RR sont de type A qui indique tout simplement l'adresse IPv4 du service indiqué.

Pour les explications pour le serveur MAIL, quelques explications intéressantes : 
> La répartition des courriers n'est pas égale, mais des priorités doivent être fixées. Le serveur dont le numéro est le plus bas a la plus haute priorité et c'est donc vers lui que la première tentative est dirigée. S'il n'est pas disponible, le serveur suivant ayant la valeur la plus basse sera choisi.
> Dans notre cas, nous ne disposons actuellement que d'un seul serveur.

Par contre, niveau VoIP, le RR pour le sip tcp et udp sont légèrement différent puisque c'est un RR de type SRV. Voilà quelques indications :

```

 * Service: le nom symbolique (commençant généralement par un symbole de soulignement) du service concerné (par exemple _sip).
 * Protocole : généralement, c'est soit "_tcp" pour TCP, soit "_udp" pour UDP.
 * Nom de domaine: le domaine de validité de l'enregistrement (pleinement qualifié au format FQDN ou local à la zone DNS en cours de  définition pour la même autorité d'origine).
 * TTL : champ standard DNS indiquant la durée de validité (Time-To-Live, durée de vie) de la réponse (en secondes).
 * Classe : champ standard DNS indiquant la classe d'adressage (c'est toujours IN pour Internet).
 * Type : l'identifiant du type d'enregistrement DNS (toujours SRV ici pour un enregistrement de service)
 * Priorité : la priorité du serveur cible (valeur entière non négative, plus elle est faible, plus ce serveur sera utilisé s'il est disponible)
 * Poids : poids relatif pour les enregistrements de même priorité 
 * Port : le numéro de port (TCP ou UDP selon le protocole ci-dessus) où le service est disponible.
 * Cible : le nom du serveur qui fournit le service concerné (doit être résolu en adresse IPv4 ou IPv6 par d'autres requêtes DNS sur les enregistrements A ou AAAA du nom de service cible) avec le protocole et sur le port indiqué.
```



***


Après avoir créé / modifié tous ces fichiers, il est maintenant possible de lancer le service bind en mode soa grâce à la commande suivante :

```shell
bind# named -c /etc/bind/named.conf -g
```
</details>

#### IPv6

Actuellement, notre ```DNS EXTERNE``` fonctionne aussi en l'IPv6.
Les modifications ont été réalisées au niveau du ```fichier de zone``` en ajoutant, pour chaque service, une ```RR de type AAAA``` indiquant l'utilisation de ```l'IPv6```.
```shell
$ORIGIN l2-1.ephec-ti.be.
$TTL 86400
@               IN     SOA      ns.l2-1.ephec-ti.be.    contact.l2-1.ephec-ti.be. (
                               	2001062501 ; serial
                                21600      ; refresh after 6 hours
                                3600       ; retry after 1 hour
                                604800     ; expire after 1 week
                                86400 )    ; minimum TTL of 1 day
	IN     NS              ns.l2-1.ephec-ti.be.
	IN      MX      10      mail.l2-1.ephec-ti.be.
ns      IN      A              135.125.101.200
ns	IN	AAAA		2001:41d0:404:200::8090

	IN	MX	10	mail
; WEB
b2b     IN      A              135.125.101.200
www	IN      A              135.125.101.200

b2b	IN	AAAA		2001:41d0:404:200::8090
www     IN      AAAA            2001:41d0:404:200::8090

; MAIL
mail	IN	A	       135.125.101.200
mail	IN	AAAA		2001:41d0:404:200::8090
smtp	IN	CNAME	       mail

; VOIP
sip	IN      A              135.125.101.200
sip	IN	AAAA		2001:41d0:404:200::8090
_sip._tcp 	SRV     0       0       5060        sip
_sip._udp	SRV     0       0       5060        sip
```




![](https://github.com/indigoua2/ServicesRSX/blob/main/img/Captura%20de%20pantalla%202021-05-27%20a%20las%2019.15.23.png)



