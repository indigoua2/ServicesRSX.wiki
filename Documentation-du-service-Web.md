# Documentation

## Guide de maintenance

Information importante : Pour le service WEB nous utilisons des VirtualHost !

> Apache divise ses fonctionnalités et ses composants en unités distinctes qui peuvent être configurées indépendamment. L'unité de base décrivant un site ou un domaine individuel s'appelle un virtualHost.

Les configurations se retrouvent dans [WEB](https://github.com/indigoua2/ServicesRSX/tree/main/Services/WEB).
Dans ce répertoire vous allez trouver plusieurs fichiers, d'abord pour le site "www.l2-1.ephec-ti.be"

* Le fichier `index.html` contenant la page statique
* Le fichier www.conf contenant les différentes directives pour le virtualHosting
* Le fichier `www-ssl.conf` qui sont les directives pour "avoir" la page en HTTPS.
   > Niveau sécurité, cette étape est indispensable

Puis, pour le site vitrine "b2b.l2-1.ephec-ti.be"
* Le fichier `index.php` contenant la page en dynamique et qui fait appel aux données se trouvant dans la DB
* Le fichier b2b.conf contenant les différentes directives pour le virtualHosting 
* Le fichier `b2b-ssl.conf` qui sont les directives pour "avoir" la page en HTTPS.
   > Niveau sécurité, cette étape est indispensable

### Configuration générale à respecter

Dans le `named.conf`, **DANS** la section `options`, il faut modifier les lignes suivantes:

```shell
listen-on-v6 { none; };
    listen-on { any;};

    dnssec-validation auto;
    allow-query  {any;};

    allow-transfer { none; };

    pid-file "/var/run/named/named.pid";

    allow-recursion { none; };
    recursion no;
```


Puis, dans le `named.conf`, **APRÈS** la section `options`, il faut ajouter la zone respective:

```shell
// ZONE EXTERNE
zone "l2-1.ephec-ti.be"{
        type master;
        file "/etc/bind/l2-1.ephec-ti.be";
};
```
## Rajout / modification d'éléments pour ce service

Pour ajouter des nouveaux RR pour ce service, il suffit d'aller modifier le fichier `l2-1.ephec-ti.be`.

Par exemple, l'ajout d'un nouveau site web `exemple`, il faut aller dans le fichier `l2-1.ephec-ti.be` et dans la section appelé `WEB` du fichier, il faut ajouté ceci :

```shell
; WEB
b2b     IN      A              135.125.101.200
www	IN      A              135.125.101.200
exemple IN      A              135.125.101.200
```
> IMPORTANT : Il faut que le site web existe précédemment et soit configuré correctement (VOIR WEB)

Une fois ceci est fait, il suffit de relancer le service et automatiquement vous devriez avoir accès au site.

## Mise à jour de BIND

Pour voir l'état de BIND9, il suffit de faire : 

```shell
$ sudo service bind9 
 * Usage: /etc/init.d/bind9 {start|stop|reload|restart|force-reload}
```
Comme vous pouvez le voir, vous avez plusieurs options en lien à votre service **bind9**

Si vous voulez le mettre à jour : 

```shell
$ sudo apt-get update && sudo apt-get upgrade
$ sudo apt-get install bind9 bind9-doc dnsutils
```


## Troubleshooting

**COMMANDES**

1. Utilisation de la commande `dig`.
   > Permet de faire des requêtes DNS à un résolveur DNS.
2. Utilisation de la commande `nmap`
   > Permet de vérifier les ports ouverts.
3. Utilisation de la commande `ping`
   > Permet de vérifier la disponibilité d'un hôte.
4. Utilisation de l'outil [MX Toolbox](http://mxtoolbox.com)
   > Permet de vérifier le bon fonctionnement du service DNS.


**VERIFICATION DE LA SYNTAXE DES FICHIERS**

#### 1. Afin de vérifier la syntaxe des fichiers
```shell
apache2# apachectl configtest
``` 

#### 2. Afin de vérifier que les fichiers de configuration sont bien rédigés et sans faute, veuillez utiliser la commande
```shell
bind# named-checkconf nomDuFichierDeConfiguration
``` 
Dans le cas où il n'y pas de faute sur le fichier, vous n'obtenez rien. Dans le cas contraire, vous obtiendrez une ligne indiquant où se situe la faute.

**CONSULTATION DES LOGS**

En cas de dysfonctionnement, n'hésitez pas à consulter le fichier `history.log` se trouvant dans le répertoire `var/log/`.

### ERREURS FRÉQUENTES

Plusieurs erreurs peuvent provoquer que notre service DNS ne marche pas / plus, voici une liste non-exhaustive.

<details>

1. En utilisant un firewall, celui-ci bloque automatiquement le port 53. 
    > Une bonne configuration du firewall est requise.
2. Mauvaise configuration du fichier de zone
    > Lisez attentivement la section 'Troubleshooting'
3. Mauvaise écoute dans le fichier `named.conf`
    > Si dans le fichier, le `listen-on` écoute sur 127.0.0.1, cela veut dire qu'il ne s'écoute qu'à lui même
    
    > Impérative de changer cela
</details>