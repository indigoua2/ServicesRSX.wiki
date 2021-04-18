# Documentation

## Guide de maintenance

Les configurations se retrouvent dans [SOA-EXTERNE](https://github.com/indigoua2/ServicesRSX/tree/main/Services/SOA-EXTERNE).
Dans ce répertoire vous allez trouver :

* Le fichier `named.conf` contenant les directives de notre SOA.
* Le fichier `l2-1.ephec-ti.be` qui contient les RR de la zone ainsi que les informations nécéssaire pour la délégation.

> Il est important d'indiquer qu'il n'y a pas de zone reverse en SOA (externe) puisque les adresses IP ne nous appartiennent pas et nous les connaissons pas !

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

#### 1. Afin de vérifier que les fichiers de zones sont bien rédigés et sans faute, veuillez utiliser la commande
```shell
bind# named-checkzone nomDuFichierDeZone nomDuFichierDeZone
``` 
Dans le cas où il n'y pas de faute sur le fichier vous obtenez un OK :
```shell
bind# named-checkzone wtl2-1.ephec-ti.be wtl2-1.ephec-ti.be 
zone wtl2-1.ephec-ti.be/IN: loaded serial 2001062501
OK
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