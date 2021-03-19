# Configuration

## Etat de fonctionnement
Toutes les fonctionnalités ont été configurées (cfr [[étapes|https://github.com/clementinesacre/AdminReseauxII/wiki/Analyse-du-service-R%C3%A9seau-interne#etapes-de-configuration]]). 

### Voici les fonctionnalités qui fonctionnent :

* Installer Bind9
    1. sudo apt-get install bind9 <br>
	→ installer bind
    2. sudo apt install bind9-doc dnsutils resolvconf ufw python-ply-doc <br>
	→ ?
    3. ps -ef | grep named <br>
        → vérifier que le processus named est bien initialisé)
    4. netstat -ltnu | grep :53 <br>
        → vérifier que le service dns écoute bien sur le port 53)

* Implémenter Bind9 (avec les différents fichiers de configuration et de zone) en tant que SOA
    * Modifier le fichier named.conf.options en précisant les instructions adéquates
        1. cd /etc/bind/ <br>
	    → aller dans le bon répertoire
        2. sudo nano named.conf.options <br>
	    → modifier named.conf.options avec les informations nécessaires

    * Créer le fichier de zone l2-1.ephec-ti.be dans le répertoire master et y mettre les instructions adéquates
        1. sudo mkdir master <br>
	    → créer un nouveau répertoire 'master' dans le répertoire /etc/bind
        2. cd master <br>
	    → s'y rendre
        3. sudo nano l2-1.ephec-ti.be <br>
	    → créer le fichier de zone en y plaçant les informations adéquates

    * Créer le fichier reverse 0.16.172.in-addr.arpa dans le répertoire master et y mettre les instructions adéquates
        1. sudo nano 0.16.172.in-addr.arpa <br>
	    → créer le fichier de zone en y plaçant les informations adéquates, toujours dans le dossier master

    * Préciser les deux fichiers de zone créés dans le named.conf.default-zones

* cd ..
* sudo nano named.conf.default-zones

A FINIR + rajouter étapes résolveur

### Ne fonctionnent pas :

Fonctionnalité X : Accès refusés aux clients internes. Message de log : <..... >. Pistes suivies : <........ >


## Fichiers de configuration

### Organisation des fichiers
Les fichiers de configuration pour ce service se trouvent dans le répertoire [SOA-INTERNE](https://github.com/clementinesacre/AdminReseauxII/tree/main/SOA-INTERNE) et [RESOLVER](https://github.com/clementinesacre/AdminReseauxII/tree/main/RESOLVER) .

Ils sont organisés de la manière suivante : 
* Les fichiers de configuration du **_SOA-INTERNE_** se retrouvent dans le répertoire **_SOA-INTERNE_**.
   1. Le fichier named.conf.options contient la configuration générale du **_SOA-INTERNE_**.
   2. Le fichier named.conf.local contient les zones correspondantes au **_SOA-INTERNE_**.
   3. Un répertoire **_MASTER_** qui contient les fichiers des zones (zone INTERNE et la zone REVERSE associée).
* Les fichiers de configuration du **_RESOLVER_** se retrouvent dans le répertoire **_RESOLVER_**.
   1. Le fichier named.conf qui contient la configuration générale du **_RESOLVER_**

#### Fichiers pour SOA-INTERNE
Le SOA-INTERNE contient d'abord un premier fichier `named.conf.options` et il contient un certain nombre de directives permettant de définir des options de configuration globale pour le serveur. 

Dans `named.conf.options` modifier les lignes suivantes : 
<details>
<pre>	
        listen-on-v6 { any; };
        listen-on { any; };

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
</pre>
</details>

Puis, il contient un autre fichier `named.conf.local` qui permet de déclarer les nouvelles zones pour lesquelles le serveur fait autorité.

<details>

```shell
// ZONE INTERNE
zone "l2-1.ephec-ti.be"{
        type master;
        file "/etc/bind/master/l2-1.ephec-ti.be";
};

// ZONE REVERSE DE LA ZONE INTERNE
zone "0.16.172-in-addr.arpa" {
        type master;
        file "/etc/bind/master/0.16.172-in-addr.arpa";
};
``` 
</details>

Puis après tous cela, on lance le service bind :

```shell
bind# named -g
```

#### Fichiers de zones
Dans un premier temps, nous avons crée le fichier de zone `l2-1.ephec-ti.be`.
<details>

```shell
$ORIGIN l2-1.ephec-ti.be.
$TTL 86400
@               IN     SOA      soa.l2-1.ephec-ti.be.     l2-1.ephec.be. (
                                2001062501 ; serial
                                21600      ; refresh after 6 hours
                                3600       ; retry after 1 hour
                                604800     ; expire after 1 week
                                86400 )    ; minimum TTL of 1 day

                IN     NS       soa.l2-1.ephec-ti.be. 

erp     IN      A               172.16.0.3 
soa     IN      A               172.16.0.2
resolv  IN      A               172.16.0.1
``` 

</details>

Puis, nous avons créé la zone inverse appelé `0.16.172.in-addr.arpa`.

<details>

```shell
$ORIGIN 0.16.172.in-addr.arpa.
$TTL 86400
@	     	IN     SOA    	soa.l2-1.ephec-ti.be.     l2-1.ephec.be. (
                    		2001062501 ; serial
                    		21600      ; refresh after 6 hours
                    		3600       ; retry after 1 hour
                    		604800     ; expire after 1 week
                    		86400 )    ; minimum TTL of 1 day

      		IN     NS     	soa.l2-1.ephec-ti.be.

1		PTR		resolv.l2-1.ephec-ti.be.
2		PTR		soa.l2-1.ephec-ti.be.
3		PTR		erp.l2-1.ephec-ti.be. 
``` 

</details>

#### Fichiers pour RESOLVER
Le RESOLVER ne contient qu'un seul fichier nommé `named.conf`. Voici sa configuration : 

Dans `named.conf`, dans la section "options" modifier les lignes suivantes :
<details>
<pre>

	allow-recursion {
		127.0.0.1;
		172.16.0.0/24;
		192.168.1.0/24;
		192.168.2.0/24;
		192.168.3.0/24;
		192.168.4.0/24;
		192.168.5.0/24;
	};

	listen-on { 127.0.0.1; };
	listen-on port 53 {any;}; 
	listen-on-v6 { none; };
</pre>
</details>

Dans `named.conf`, APRES la section "options" il faut ajouter les lignes suivantes :

<details>
<pre>

// ZONE INTERNE ==> Envoie requete au SOA
zone "l2-1.ephec-ti.be" {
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

</pre>
</details> 