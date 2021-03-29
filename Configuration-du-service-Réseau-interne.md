# Configuration

## Etat de fonctionnement
Cette page parle des différentes fonctionnalités configurées (cfr [[étapes|https://github.com/clementinesacre/AdminReseauxII/wiki/Analyse-du-service-R%C3%A9seau-interne#etapes-de-configuration]]). 

### Fonctionnalités qui fonctionnent :

<details>
<summary>Voir plus</summary>

- [x] Installer Bind9

- [x] Implémenter Bind en tant que SOA interne (avec les différents fichiers de configurations et de zones)
   - [x] Modifier le fichier named.conf.options en précisant les instructions adéquates
   - [x] Créer le fichier de zone intranet.ephec-ti.be dans le répertoire master et y mettre les instructions adéquates
   - [x] Créer le fichier reverse 0.16.172.in-addr.arpa dans le répertoire master et y mettre les instructions adéquates
   - [x] Préciser les deux fichiers de zone créés dans le named.conf

- [x] Implémenter Bind en tant que résolveur
   - [ ] Création de la zone de recherche directe fresh.local, copier le modèle de zone db.local en le renommant en db.fresh.local
   - [ ] Création de la zone de recherche inversée fresh.local
   - [x] Paramétrage de named.conf avec les zones

- [ ] Implémenter le site intranet

- [x] Modéliser un nombre représentatif de postes utilisateurs (via docker)

</details>

### Fonctionnalités qui ne fonctionnent pas :

<details>
<summary>Voir plus</summary>

- [x] **Fonctionnalité "résolveur" au 21-03-2021** : répond bien au "dig ns.intranet.ephec-ti.be" mais pas au "dig 172.168.0.2". <br>
**Pistes suivies** : Chercher des fautes de syntaxe dans les différents fichiers (de zones et de configuration du résolveur et du soa interne)

</details>


## Fichiers de configuration

### Organisation des fichiers
Les fichiers de configuration pour ce service se trouvent dans les répertoires [SOA-INTERNE](https://github.com/indigoua2/ServicesRSX/tree/main/Services/SOA-INTERNE) et [RESOLVER](https://github.com/indigoua2/ServicesRSX/tree/main/Services/RESOLVER) .

Ils sont organisés de la manière suivante : 
* Les fichiers de configuration du **_SOA-INTERNE_** se retrouvent dans le répertoire **_SOA-INTERNE_**.
   1. Le fichier **named.conf** qui contient la configuration générale ainsi que les différentes zones correspondantes au *SOA INTERNE*.
   2. Un répertoire **_master_** qui contient les fichiers des zones (zone INTERNE et la zone REVERSE associée).

* Les fichiers de configuration du **_RESOLVER_** se retrouvent dans le répertoire **_RESOLVER_**.
   1. Le fichier named.conf qui contient la configuration générale du **_RESOLVER_**


### Fichiers pour le SOA-INTERNE

<details>
<summary>Voir plus</summary>

Le SOA-INTERNE contient d'abord un premier fichier `named.conf`. Celui-ci contient un certain nombre de directives permettant de définir des options de configuration globales pour le serveur. Ce fichier permet également de déclarer les nouvelles zones pour lesquelles le serveur fait autorité. Il faut donc y ajouter/modifier les lignes suivantes ;


```shell	
options {
        listen-on-v6 { any; };
    	listen-on { 
		127.0.0.1;
		172.16.0.2;
    	};

        recursion no;
        # Uniquement les requêtes autorisé le réseau interne
        allow-query  {
		172.16.0.0/24;
		192.168.1.0/24;
		192.168.2.0/24;
		192.168.3.0/24;
		192.168.4.0/24;
		192.168.5.0/24;
		127.0.0.1;
        }; 
};

// ZONE INTERNE
zone "intranet.ephec-ti.be"{
        type master;
        file "/etc/bind/master/intranet.ephec-ti.be";
};

// ZONE REVERSE DE LA ZONE INTERNE
zone "0.16.172.in-addr.arpa" {
        type master;
        file "/etc/bind/master/0.16.172.in-addr.arpa";
};
        
```


### Fichiers de zones
Dans un premier temps, nous avons crée le fichier de zone `intranet.ephec-ti.be`.


```shell
$ORIGIN intranet.ephec-ti.be.
$TTL 86400
@               IN     SOA      ns.intranet.ephec-ti.be.     intranet.ephec.be. (
                                2001062501 ; serial
                                21600      ; refresh after 6 hours
                                3600       ; retry after 1 hour
                                604800     ; expire after 1 week
                                86400 )    ; minimum TTL of 1 day

@                IN     NS       ns.intranet.ephec-ti.be. 

erp     IN      A               172.16.0.3 
ns      IN      A               172.16.0.2
resolv  IN      A               172.16.0.1
db	IN      A	        172.16.0.4
``` 

Ensuite, nous avons créé la zone reverse, appelée `0.16.172.in-addr.arpa`.

```shell
$ORIGIN 0.16.172.in-addr.arpa.
$TTL 86400
@               IN     SOA      ns.intranet.ephec-ti.be.     intranet.ephec.be. (
                                1 ; serial
                                3600      ; refresh after 6 hours
                                600       ; retry after 1 hour
                                86400     ; expire after 1 week
                                86400 )    ; minimum TTL of 1 day

@       IN     NS     	ns.intranet.ephec-ti.be.

1		PTR		resolv.intranet.ephec-ti.be.
2		PTR		ns.intranet.ephec-ti.be.
3		PTR		erp.intranet.ephec-ti.be.
4		PTR		db.intranet.ephec-ti.be.
``` 

***


Après avoir créé / modifié tous ces fichiers, il est maintenant possible de lancer le service bind en mode soa grâce à la commande suivante :

```shell
bind# named -c /etc/bind/named.conf -g
```
</details>


### Fichiers pour le RESOLVER

<details>
<summary>Voir plus</summary>

Le **_RESOLVER _** ne contient qu'un seul fichier, nommé `named.conf`. Sa configuration est la suivante : 

Dans `named.conf`, DANS la section "options", il faut modifier les lignes suivantes :

```shell
	allow-recursion {
		127.0.0.1/32;
		172.16.0.0/24;
		192.168.1.0/24;
		192.168.2.0/24;
		192.168.3.0/24;
		192.168.4.0/24;
		192.168.5.0/24;
	};

	listen-on { 
		127.0.0.1; 
		172.16.0.1; 
	}; 
	listen-on port 53 {any;}; 
	listen-on-v6 { none; };
```

Dans `named.conf`, APRES la section "options", il faut ajouter les lignes suivantes :

```shell
// ZONE INTERNE ==> Envoie requete au SOA
zone "intranet.ephec-ti.be" {
	type forward;
	forwarders {172.16.0.2;};
	forward only;
};

// ZONE REVERSE ==> Envoie la requete inverse au SOA  
zone "0.16.172.in-addr.arpa" {                                                                  
        type forward;                                                                   
        forwarders {172.16.0.2;};                                                      
        forward only;                                                                   
}; 
``` 


***


Après avoir modifié ce fichiers, il est maintenant possible de lancer le service bind en mode résolveur grâce à la commande suivante :

```shell
bind# named -c /etc/bind/named.conf -g
```

</details>