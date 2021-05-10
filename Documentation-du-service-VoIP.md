## Organisation des configurations 

Toute la configuration de la VoIp se situe dans le répertoire : `/Services/INTERNE/VOIP/fichiers`. On y retrouve notamment : 
* Le fichier `extensions.conf` contenant le plan de numérotation séparés en sections ainsi que les contextes.
* Le fichier `features.conf` contenant des paramètres de fonctions, ici ce fichier permet la redirection.
* Le fichier `sip.conf` qui est le fichier de configuration pour les canaux SIP Asterisk , pour les appels entrants et sortants.
* Le fichier `users.conf` destiné à définir un/des utilisateur(s).
* Le fichier `voicemail.conf` permettant la configuration de la messagerie vocale d'Astérisk.

## Modifier les éléments du service[*](http://idfsat.blogspot.com/2013/12/configuration-dasterisk-et-creation-des.html)
### Ajouter un contexte 
Pour ajouter un nouveau contexte, il suffit d'en ajouter un dans le fichier `extensions.conf` en suivant ce modèle : 
```
[<nom du contexte>]
exten => _6XXX,1,Dial(SIP/${EXTEN},20)
exten => _6XXX,2,Hangup()
```
<details>
 
* **exten** déclare l'extension.
* **6XXX** prend les numéros de 6000 à 6999.
* **1** étant la priorité de l'extension.
* **Dial** étant l'application qui va être utilisée.
* **SIP** étant le protocole qui va être utilisé.
* **${EXTEN}** fait en sorte que si on appelle le 6001 la variable ${EXTEN} prendra comme valeur 6001.
* **20** étant le temps d’attente avant de passer a l’étape suivante.
* **Hangup()** permet de raccrocher si il n’y a pas de réponses au bout des 20 secondes.
 
</details>
 
Pour **supprimer** un contexte, il suffit d'effacer sa configuration.

### Ajouter un utilisateur
Pour ajouter un utilisateur et donc un nouveau numéro il suffit d'ajouter un utilisateur dans le fichier `users.conf` en suivant ce modèle : 
```
[<numéro>](default_template)
fullname = Exemple
username = exemple
secret= <mot de passe>
context = <context>
```
Pour **supprimer** un utilisateur, il suffit d'effacer sa configuration.  

## Mise à jour des éléments du service[*](http://www.asteriskdocs.org/en/3rd_Edition/asterisk-book-html-chunk/Installing_id292827.html)
Pour voir la version d'Asterisk il faut faire : 
```shell
asterisk -r
core show version
```
Pour mettre à jour le service il suffit de faire : 
```shell
$ cd ~/src/asterisk-complete/asterisk/1.8.<your version number>/
$ ./configure
$ make
$ make install
```

## Troubleshooting
**Commandes :**
1. Utilisation de la commande `dig`.
   > Permet de faire des requêtes DNS à un résolveur DNS.
2. Utilisation de la commande `nmap`
   > Permet de vérifier les ports ouverts.
3. Utilisation de la commande `ping`
   > Permet de vérifier la disponibilité d'un hôte.
4. Utilisation de l'outil [MX Toolbox](http://mxtoolbox.com)
   > Permet de vérifier le bon fonctionnement du service DNS.

**Vérifier la syntaxe des fichiers**

#### 1. Afin de vérifier que les fichiers de zones sont bien rédigés et sans faute, veuillez utiliser la commande
```shell
bind# named-checkzone nomDuFichierDeZone nomDuFichierDeZone
``` 
Dans le cas où il n'y pas de faute sur le fichier vous obtenez un OK :
```shell
bind# named-checkzone l2-1.ephec-ti.be l2-1.ephec-ti.be 
zone l2-1.ephec-ti.be/IN: loaded serial 2001062501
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