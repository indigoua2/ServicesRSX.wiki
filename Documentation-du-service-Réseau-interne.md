# Guide de maintenance
## Organisation des configurations

### DNS

La configuration du DNS interne se trouve dans le [SOA-INTERNE](https://github.com/indigoua2/ServicesRSX/tree/main/Services/INTERNE/SOA-INTERNE), on y retrouve : 
* Le fichier `named.conf` avec les directives du SOA interne et sa zone reverse.
* Le fichier  `resolv.conf` indiquant l'adresse du nameserver.
* Le fichier `intranetephec-ti.be` contenant les RR de la zone.

### Apache2

La configuration de l'intranet se trouve dans l'[ERP](https://github.com/indigoua2/ServicesRSX/tree/main/Services/INTERNE/ERP), on y retrouve : 
* Le fichier `apache2.conf` avec les directives du serveur web.
* Le fichier `index.php` étant la page web de l'intranet.
* Le fichier `intranet.conf`qui permet le virtual hosting et contient les adresses ip que l'on va accepter en zone interne.
* Le fichier `resolv.conf` indiquant l'adresse du nameserver.

## Modifier les éléments dans le service

### DNS 

Pour ajouter un nouveau sous-réseau : 
  > Il faut modifier le `named.conf.options` du SOA-INTERNE et ajouter l'adresse du sous-réseau dans le allow-query. 
  > Dans le cas du RESOLVER, il faut modifier le `named.conf` et ajouter l'adresse du sous-réseau dans le `allow-recursion`.

### Apache2

Pour ajouter un nouveau site web :
1. Créer un nouveau fichier `.php` ou `.html`.
2. Créer son fichier de configuration `exemple.conf` en y précisant le chemin vers le site.
3. Ajouter dans le fichier de zone l2-1.ephec-ti.be le RR pour le WEB : 
```
exemple IN     A      135.125.101.200
```
4. Relancer le service et le nouveau site sera accessible.

Pour modifier un site web existant : 
 > Il suffit de modifier le `index.php` de l'ERP.

Pour supprimer un site web : 
1. Supprimer le fichier avec la page web `.php` ou `.html`.
2. Supprimer son fichier `.conf`.
3. Retirer son RR de la zone `l2-1.ephec-ti.be`.
4. Le site est alors supprimé.

## Mettre à jour le service

### Bind9

<details>
 
Pour voir l'état de **BIND9**, il suffit de faire : 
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
 
</details>
 
### Apache2
 
<details>
 
 Pour voir la version d'**Apache2** : 
```
sudo apache2ctl -v
```
Pour les mises à jour, la première étape consiste à lire l'annonce de la sortie de la nouvelle version et le fichier `CHANGES` dans la distribution des sources afin de déceler toutes les modifications qui pourraient affecter votre site.
 
Pour une mise à jour mineure[*](http://httpd.apache.org/docs/current/fr/install.html) , il faut aller dans le répertoire `build` puis dans le fichier `config.nice`. Il vous suffit de copier le fichier `config.nice` dans l'arborescence des sources de la nouvelle version, de l'éditer pour effectuer toute modification souhaitée, et de lancer : 
```
$ ./config.nice
$ make
$ make install
$ PREFIX/bin/apachectl -k graceful-stop
$ PREFIX/bin/apachectl -k start
```
Une autre façon de mettre à jour Apache2 : 
```
$ sudo apt-get update && sudo apt-get upgrade
$ sudo apt install apache2
```

</details>

## Troubleshooting

### Consultation des logs

En cas de dysfonctionnement au niveau DNS, n'hésitez pas à consulter le fichier `history.log` dans le répertoire `var/log/`.
 
Dans le cas d'Apache[*](https://www.digitalocean.com/community/tutorials/how-to-troubleshoot-common-apache-errors), grâce à la commande `journalctl` les logs d'Apache sont séparés des log d'erreur, toutes les erreurs concernant Apache sont alors reprises du démarrage jusqu'à l'arrêt du service. Vous pouvez également consulter le fichier `error.log` et le fichier `access.log` se trouvant tout les deux dans le répertoire var/log/apache2/.

error.log

>C'est l'endroit où Apache envoie des informations de diagnostic et enregistre les erreurs qu'il rencontre lors du traitement des demandes. C'est le premier endroit à consulter lorsqu'un problème survient au démarrage du serveur ou dans son fonctionnement, car il contient souvent des détails sur ce qui n'a pas fonctionné et sur la façon de le résoudre.

access.log

>Les access.log d'Apache stockent des informations sur les événements qui se sont produits sur votre serveur web Apache. Par exemple, lorsqu'une personne visite votre site web, un log est enregistré et stocké pour fournir à l'administrateur du serveur web Apache des informations telles que l'adresse IP du visiteur, les pages qu'il a consultées, les codes d'état, le navigateur utilisé, etc...

### Commandes

1. Utilisation de la commande `dig`.
   > Permet de faire des requêtes DNS à un résolveur DNS
2. Utilisation de la commande `nmap`
   > Permet de vérifier les ports ouverts
3. Utilisation de la commande `ping`
   > Permet de vérifier la disponibilité d'un hôte
4. Utilisation de l'outil [MX Toolbox](http://mxtoolbox.com)
   > Permet de vérifier le bon fonctionnement du service DNS
5. Utilisation de la commande `elinks`
   > Permet de lancer la page web depuis la ligne de commande
6. Utilisation de `curl`
   > Permet de vérifier la connectivité aux URLs

### Vérification de la syntaxe des fichiers

#### 1. Afin de vérifier que les fichiers de zones sont bien rédigés et sans faute, veuillez utiliser la commande
```shell
bind# named-checkzone nomDuFichierDeZone nomDuFichierDeZone
``` 
Dans le cas où il n'y pas de faute sur le fichier vous obtenez un OK :
```shell
bind# sudo named-checkzone intranet.ephec-ti.be intranet.ephec-ti.be 
zone intranet.ephec-ti.be/IN: loaded serial 2001062501
OK
``` 

#### 2. Afin de vérifier que les fichiers de configuration sont bien rédigés et sans faute, veuillez utiliser la commande
```shell
bind# named-checkconf nomDuFichierDeConfiguration
``` 
Dans le cas où il n'y pas de faute sur le fichier, vous n'obtenez rien. Dans le cas contraire, vous obtiendrez une ligne indiquant où se situe la faute.

#### 3. Vérifier la syntaxe des fichiers Apache2
```shell
apache2# apachectl configtest
``` 

### Erreurs fréquentes

Plusieurs erreurs peuvent provoquer que notre service DNS ne marche pas / plus, voici une liste non-exhaustive.

<details>

1. En utilisant un firewall, celui-ci bloque automatiquement le port 53. 
    > Une bonne configuration du firewall est requise.
2. Mauvaise configuration des fichiers de zones
    > Lisez attentivement la section 'Troubleshooting'

</details>

Plusieurs erreurs[*](https://www.acunetix.com/websitesecurity/troubleshooting-tips-for-apache/) peuvent provoquer un dysfonctionnement du serveur Apache : 
 
<details>
 
1. Une mauvaise configuration du fichier `httpd.conf` : 
 > il suffit d'utiliser la commande `apachectl -configtest` pour un système Unix ou depuis le répertoire `bin` sur Windows exécuter `httpd.exe -t`. Si une erreur est détectée, la commande l'indiquera (orthographe, ...), une fois le problème réglé il est recommandé de relancer la commande afin de voir si aucune autre erreur n'est présente.
 
2. L'utilisation d'une ancienne version d'Apache peut être obsolète. En effet, certaines anciennes versions contiennent des bugs et autres problèmes. 
 > Pour mettre à jour la version d'Apache veuillez vous référer à la section ci-dessus "Mettre à jour le service".
 
</details>
