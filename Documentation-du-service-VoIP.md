## Organisation des configurations 

Toute la configuration de la VoIp se situe dans le répertoire : `/Services/INTERNE/VOIP/fichiers`. On y retrouve notamment : 
* Le fichier `extensions.conf` contenant le plan de numérotation séparés en sections ainsi que les contextes.
* Le fichier `features.conf` contenant des paramètres de fonctions, ici ce fichier permet la redirection.
* Le fichier `sip.conf` qui est le fichier de configuration pour les canaux SIP Asterisk , pour les appels entrants et sortants.
* Le fichier `users.conf` destiné à définir un/des utilisateur(s).
* Le fichier `voicemail.conf` permettant la configuration de la messagerie vocale d'Astérisk.

## Modifier les éléments du service
### Ajouter un numéro 
Pour ajouter un utilisateur et donc un nouveau numéro il suffit de : 
1. Ajouter un utilisateur dans le fichier `users.conf` en suivant ce modèle[*](http://idfsat.blogspot.com/2013/12/configuration-dasterisk-et-creation-des.html) : 
```
[<numéro>](default_template)
fullname = Exemple
username = exemple
secret= <mot de passe>
context = <context>
```
### Supprimer un numéro
### Modifier un numéro

## Mise à jour des éléments du service


## Troubleshooting
### Commandes
### Logs


## Erreurs fréquentes