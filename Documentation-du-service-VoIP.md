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

## Mise à jour des éléments du service


## Troubleshooting
### Commandes
### Logs


## Erreurs fréquentes