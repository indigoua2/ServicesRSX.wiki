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


### Modifier des éléments

* AJOUTER - MODIFIER - SUPPRIMER UN UTILISATEUR

<details>
<summary>&emsp; Voir plus</summary><br>

Pour **ajouter** un utilisateur, il est nécessaire d'aller modifier le script ```create-users.sql``` en y ajoutant les lignes suivantes : 
```sql
INSERT INTO `mail`.`utilisateurs`
(`id_domaine`, `mdp` , `email`, `dossier`)
VALUES
('ID_DOMAINE', ENCRYPT(MDP, CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'NOM@DOMAINE', 'DOSSIER');
```
Où : 
* ID_DOMAINE représente l'identifiant du domaine dans lequel on souhaite ajouter l'utilisateur. Dans notre cas il n'y a qu'un domaine, et c'est ```l2-1.ephec-ti.be```.
* MDP représente le mot de passe que l'utilisateur utilisera pour se connecter à sa boite mail.
* NOM représente le nom que l'utilisateur souhaite utiliser pour son email.
* DOMAINE est le nom de domaine correspondant à ID_DOMAINE.
* DOSSIER représente le dossier dans lequel les mails de l'utilisateur sont stockés.


Si l'on souhaite **supprimer** un utilisateur, c'est également dans ce fichier-là qu'il faudra effectuer la suppression. <br>
Même chose pour **modifier** un utilisateur (mot de passe, nom, domaine, ...), c'est dans le script ```create-users.sql``` qu'il faut effectuer la modification.

***


</details>

* AJOUTER - MODIFIER - SUPPRIMER UN DOMAINE

<details>
<summary>&emsp; Voir plus</summary><br>

Pour **ajouter** un domaine, il est nécessaire d'aller modifier le script ```create-users.sql``` en y ajoutant les lignes suivantes : 
```sql
INSERT INTO `mail`.`domaine`
(`nom_domaine`)
VALUES
('NOM_DOMAINE');
```
Où : 
* NOM_DOMAINE représente le nom de domaine que l'on souhaite ajouter. Il est nécessaire que ce domaine existe au préalable si nous souhaitons l'utiliser.


Si l'on souhaite **supprimer** un domaine, c'est également dans ce fichier-là qu'il faudra effectuer la suppression. <br>
Même chose pour **modifier** un domaine, c'est dans le script ```create-users.sql``` qu'il faut effectuer la modification.

***

</details>

* ENVOYER UN MAIL

<details>
<summary>&emsp; Voir plus</summary><br>

Pour **envoyer un email**, il suffit de se connecter à la boite mail du client, et ce, via la commande suivante : 
```shell
mutt -f imap://135.125.101.200:993 
````

***

</details>




### Mise à jour des différents éléments du service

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
```shell
$ sudo apt-get install -y dovecot-core dovecot-imapd dovecot-mysql
$ sudo apt-get install -y dovecot-sieve dovecot-managesieved
```

</details>

<details>
<summary>&emsp; MariaDB</summary><br>

Pour mettre à jour la base de données **MariaDB**, il est nécessaire d'exécuter les commandes suivantes : 
```shell
$ sudo apt update
$ sudo apt-get install mariadb-server -y
```

</details>



### Troubleshooting

En cas de dysfonctionnement au niveau Mail, n'hésitez pas à consulter le fichier de logs des différents services (ceux-ci se trouvent généralement dans le dossier ```/var/log/```). <br>

Il est également possible de débuguer les services grâce à des _commandes_ précises ;

<details>
<summary>&emsp; Commandes Postfix</summary><br>

1. Voir le status de Postfix. ([[1|https://unix.stackexchange.com/questions/187335/test-if-postfix-is-running]])
   > service postfix status
2. Vérifier si le domaine existe. ([[2|http://troubleshooters.com/emailtech/imap_troubleshooting.htm]])
   > dig smtp.l2-1.ephec-ti.be
3. Vérifier si les connexions SMTP sont établies sur le port 25. ([[3|https://ashraflinux.wordpress.com/useful-postfix-commands-to-troubleshooting-postfix-issue/]])
   > netstat -ant | grep 25
4. Vérifier la file d'attente de postfix. ([[3|https://ashraflinux.wordpress.com/useful-postfix-commands-to-troubleshooting-postfix-issue/]])
   > #mailq
5. Vérifier l'authentification sasl SASL (utilisé par posfix pour l'authentification SMTP). ([[3|https://ashraflinux.wordpress.com/useful-postfix-commands-to-troubleshooting-postfix-issue/]])
   > tail -f /var/log/messages|grep sasl
6. Vérifier les logs de posfix. ([[3|https://ashraflinux.wordpress.com/useful-postfix-commands-to-troubleshooting-postfix-issue/]])
   > tail -f /var/log/maillog|grep postfix

</details>

<details>
<summary>&emsp; Commandes Dovecot</summary><br>

1. Vérifier le status de Dovecot ([[4|https://www.2daygeek.com/start-stop-restart-enable-reload-dovecot-mail-server-service-in-linux/]])
   > service dovecot status
2. Vérifiez si le domaine existe. ([[2|http://troubleshooters.com/emailtech/imap_troubleshooting.htm]])
   > dig imap.l2-1.ephec-ti.be
3. à remplir ([[2|http://troubleshooters.com/emailtech/imap_troubleshooting.htm]])
   > openssl s_client -connect imap.l2-1.ephec-ti.be:993 -quiet 
4. Voir chaque option de configuration de Dovecot. ([[2|http://troubleshooters.com/emailtech/imap_troubleshooting.htm]])
   > dovecot -a 
5. Voir chaque option de configuration de Dovecot qui sont différentes des valeurs par défaut du programme dovecot, éléments que nous avons donc modifié. ([[2|http://troubleshooters.com/emailtech/imap_troubleshooting.htm]])
   > dovecot -n 

</details>

<details>
<summary>&emsp; Commandes MariaDB</summary><br>

1. Vérifier le status de MariaDB. ([[5|https://kerneltalks.com/tools/how-to-start-stop-restart-mariadb-server-in-linux/]])
   > service mysql status 
2. Vérifier l'emplacement du fichier socket Unix. ([[6|https://mariadb.com/kb/en/troubleshooting-connection-issues/]])
   > netstat -ln | grep mysqld
3. Vérifier quelles options de configuration le serveur MariaDB utilise à partir de ses fichiers d'options. ([[7|https://mariadb.com/kb/en/what-to-do-if-mariadb-doesnt-start/]])
   > my_print_defaults --mysqld

</details>


### Erreurs fréquentes

Plusieurs erreurs peuvent provoquer des erreurs pour le service Mail. Voici une liste non-exhaustive :

<details>
<summary>&emsp; Voir plus</summary><br>

1. En utilisant un firewall mal configuré, cela pourrait bloquer les différents ports requis (993, 25, 220, 465, 110, 143).
> Une bonne configuration du firewall est requise.

2. Une mauvaise configuration des fichiers de configuration pour les différents.
> Lisez attentivement la section 'Troubleshooting'.

3. Il est également possible de recevoir une erreur de type "Postfix relay via SES : 530 Authentication Required".
> Soit le nom d'utilisateur et/ou le mot de passe SMTP ne sont pas corrects ; 

> Soit le niveau de sécurité SMTP TLS côté client n'est pas suffisant comme requis par le serveur de messagerie. 

</details>


<h6>Toutes les sources concernant l'analyse de la documentation du service Mail peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-Mail#analyse-documentation]].</h6>