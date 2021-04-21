# Documentation

## ERP 

### Guide de maintenance

Pour ajouter un nouveau siteweb :
 > Créer un nouveau fichier `.`
 >  

Pour modifier un siteweb existant : 
 > Il faut modifier le `index.php` de l'ERP.

Pour supprimer un siteweb : 
 > Supprimer le ``.

### Troubleshooting

### Mettre à jour le service

## DNS interne

### Guide de maintenance

Pour ajouter un nouveau sous-réseau : 
  > Il faut modifier le `named.conf.options` du SOA-INTERNE et ajouter l'adresse du sous-réseau dans le allow-query. 
  > Dans le cas du RESOLVER, il faut modifier le `named.conf` et ajouter l'adresse du sous-réseau dans le `allow-recursion`.

### Troubleshooting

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
bind# sudo named-checkzone intranet.ephec-ti.be intranet.ephec-ti.be 
zone intranet.ephec-ti.be/IN: loaded serial 2001062501
OK
``` 

#### 2. Afin de vérifier que les fichiers de configuration sont bien rédigés et sans faute, veuillez utiliser la commande
```shell
bind# named-checkconf nomDuFichierDeConfiguration
``` 
Dans le cas où il n'y pas de faute sur le fichier, vous n'obtenez rien. Dans le cas contraire, vous obtiendrez une ligne indiquant où se situe la faute.

**CONSULTATION DES LOGS**

En cas de dysfonctionnement, n'hésitez pas à consulter le fichier `var/log/syslog`.

### ERREURS FRÉQUENTES

Plusieurs erreurs peuvent provoquer que notre service DNS ne marche pas / plus, voici une liste non-exhaustive.

<details>

1. En utilisant un firewall, celui-ci bloque automatiquement le port 53. 
    > Une bonne configuration du firewall est requise.
2. Mauvaise configuration des fichiers de zones
    > Lisez attentivement la section 'Troubleshooting'

</details>

### Mettre à jour le service