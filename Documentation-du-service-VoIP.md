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
 
Pour **supprimer** un contexte, il suffit d'effacer sa configuration. Pour **modifier** un contexte existant, il suffit de le modifier dans le fichier `extensions.conf`.

### Ajouter un utilisateur
Pour ajouter un utilisateur et donc un nouveau numéro il suffit d'ajouter un utilisateur dans le fichier `users.conf` en suivant ce modèle : 
```
[<numéro>](default_template)
fullname = Exemple
username = exemple
secret= <mot de passe>
context = <context>
```
Pour **supprimer** un utilisateur, il suffit d'effacer sa configuration. Pour **modifier** un utilisateur existant, il suffit de le modifier dans le fichier `users.conf`. 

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
**Commandes[*](https://www.voip-info.org/asterisk-cli/) :**
 
<details>
 
1. Utilisation de la commande `dig`
   > Permet de faire des requêtes DNS à un résolveur DNS.
2. Utilisation de la commande `nmap`
   > Permet de vérifier les ports ouverts.
3. Utilisation de la commande `ping`
   > Permet de vérifier la disponibilité d'un hôte.
4. Utiliser la commande `show dialplan`
   > Pour afficher le plan de numérotation.
5. Utiliser la commande `show codecs`
   > Pour afficher les informations sur les codecs.
6. Utiliser la commande `sip show channels`
   > Pour afficher les canaux sip actifs.
7. Utiliser la commande `sip show users`
   > Pour afficher la liste des utilisateurs sip.   
 
</details>
 

**Vérifier la syntaxe des fichiers :**

Afin de vérifier que nous n’avons pas fait d’erreur de syntaxe, nous pouvons utiliser la commande `sip reload` afin de reloader la configuration.[*](https://blog.malandra.be/asterisk-configuration/)

**Consultation des logs :**

Dans le répertoire `/var/log/asterisk/cdr-csv/Master.csv` se trouvent l'historique de tous les appels.[*](https://www.voip-info.org/asterisk-debugging/#MessageLog) 

## Erreurs fréquentes

Plusieurs erreurs peuvent provoquer que notre service Asterisk ne marche pas / plus, voici une liste non-exhaustive : 

<details>

1. Nous avons rencontré quelques soucis avec les application Zoiper et Linphone (impossible de se connecter avec un utilisateur sip, impossible d'accéder à la boite vocale, ...). L'unique solution trouvée était de réinstaller l'application.
2. Un message d'erreur peut s'afficher quand on essaye de faire un appel, vous trouverez [ici](https://hivoox.fr/blog/erreurs-sip.html) une liste des codes d'erreurs ainsi que leur signification.
 
</details>