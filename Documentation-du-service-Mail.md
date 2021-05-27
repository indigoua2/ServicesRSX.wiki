# Documentation

## Guide de maintenance

### Organisation des configurations

Les configurations se trouvent dans [[MAIL|https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ/MAIL]]. Dans ce répertoire, vous allez trouver : 
* le répertoire **DB**
    * le fichier ```create-db.sql```, qui est un script permettant de créer la base de données contenant le nom de domaine et les emails des futurs utilisateurs.
    * le fichier ```create-users.sql```, qui est un script permettant d'ajouter le nom de domaine ainsi que les différents utilisateurs.
* le répertoire **Dovecot**
    * le fichier ```10-auth.conf```, qui permet l'authentification à la base de données avec des utilisateurs virtuels.
    * le fichier ```10-mail.conf```, qui permet de choisir la boîte mail que l'on souhaite utiliser.
    * le fichier ```10-master.conf```, qui permet defaire le lien entre Dovecot et Postfix.
    * le fichier ```10-ssl.conf```, qui contient les principaux paramètres SSL (où se situe le certificat ainsi que la clé SSL).
    * le fichier ```20-lmtp.conf```, qui permet de filtrer les courriers.
    * le fichier ```auth-sql.conf.ext```, qui permet l'authentification des utilisateurs SQL.
    * le fichier ```default.sieve```, qui permet de déplacer automatiquement les courriels indésirables de la boîte de réception vers le dossier indésirable SPAMs.
    * le fichier ```dovecot-sql.conf.ext```, qui permet d'indiquer à Dovecot comment accéder à la base de données et où trouver les informations sur les utilisateurs et comptes de messagerie.
    * le fichier ```dovecot.conf```, qui est le fichier de configuration de Dovecot.
* le répertoire **Postfix**
    * le fichier ```generic```, qui permet de faire un mappage générique avec un fichier indexé. 
    * le fichier ```main.cf```, qui contient tous les paramètres de configuration de Postfix (SSL/TLS, SASL, et la configuration générale).
    * le fichier ```master.cf```, qui contient les configurations des process de Postfix.
    * le fichier ```mysql-virtual-mailbox-domains.cf```, qui permet à Postfix de faire une requête vers la base de données afin d'obtenir le nom de notre domaine.
    * le fichier ```mysql-virtual-mailbox-maps.cf```, qui permet à Postfix de faire une requête vers la base de données afin d'obtenir les adresses mail s'y trouvant.



### Ajouter / modifier / supprimer des éléments dans le service

* Ajouter - supprimer - modifier un utilisateur
* Ajouter un domaine
* Envoyer un mail


### Mettre à jour les différents éléments du service

<details>
<summary>&emsp; Postfix</summary><br>

Pour mettre à jour **Postfix**, il est nécessaire d'exécuter les commandes suivantes : 
```shell
$ sudo apt update
$ sudo apt-get install -y postfix postfix-mysql
```

</details>


<details>
<summary>&emsp; Dovecot</summary><br>

Pour mettre à jour **Dovecot**, il est nécessaire d'exécuter les commandes suivantes : 
```
$ sudo apt-get install -y dovecot-core dovecot-imapd dovecot-mysql
$ sudo apt-get install -y dovecot-sieve dovecot-managesieved
```

</details>


<details>
<summary>&emsp; MariaDB</summary><br>

Pour mettre à jour la base de données **MariaDB**, il est nécessaire d'exécuter les commandes suivantes : 
```
$ sudo apt update
$ sudo apt-get install mariadb-server -y
```

</details>



### Comment trouver l’information pour troubleshooter d’éventuels dysfonctionnements (logs)

<details>
<summary>&emsp; Postfix</summary><br>

</details>


<details>
<summary>&emsp; Dovecot</summary><br>

</details>


<details>
<summary>&emsp; MariaDB</summary><br>

</details>


### Erreurs fréquentes dans les configurations du service et comment les corriger






