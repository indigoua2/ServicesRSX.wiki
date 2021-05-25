# Etat de fonctionnement

- [X] Installation de Postfix
- [X] Installation de Dovecot
- [X] Fichiers des configurations sont réalisés
- [X] Implémentation d'un docker-compose
- [X] Chaque employé possède son adresse mail
- [X] L’adresse contact@l2-1.ephec-ti.be existe
- [X] Communications :
   - [X] Il est possible d'envoyer des mails entre personnes de l’entreprise
   - [X] Il est possible d’envoyer des mails depuis n’importe quelle adresse vers une adresse de l’entreprise
   - [ ] Il est possible d'envoyer un mail depuis une adresse de l’entreprise vers l’extérieur
- [X] Récupération d'email : 
   - [X] Les boîtes mail liées à ces adresses sont consultables depuis le serveur (fichier mailbox)
   - [X] Les boîtes mail liées à ces adresses sont consultables par POP/IMAP depuis l’entreprise
   - [X] Les boîtes mail liées à ces adresses sont consultables par POP/IMAP depuis n’importe où (utilisation de Thundrbird)

# Configuration des fichiers

## Organisation des fichiers 

Toute la configuration se trouve dans le répertoire MAIL, dans celui-ci on trouve notamment le `Dockerfile` ainsi que 3 autres répertoires : Postfix, Dovecot et DB contenant leur configuration respective.

## Postfix
 
Comme dit précédemment, le répertoire Postfix contient sa configuration, on y retrouve donc les fichiers : `main.cf`,`master.cf`, `generic`, `mysql-virtual-mailbox-maps.cf` et `mysql-virtual-mailbox-domains.cf`.

### main.cf
  
Le fichier `main.cf` contient tous les paramètres de Postfix, ceux-ci peuvent être affichés avec la commande `postconf`. Dans ce fichier, on va configurer les options de Postfix. On y retrouve la configuration de SSL / TLS (protocole cryptographique), SASL (prend en charge l'authentification) et la configuration générale (nom de domaine, utilisation de la DB avec les utilisateurs, ...). 
  
<details>
 
```

smtpd_banner = $myhostname ESMTP $mail_name (Ubuntu)     # Texte dans la bannière SMTP   
biff = no                                                # Permet d'avoir une notification de nouvel email grâce à la commande "biff y"
append_dot_mydomain = no                                 # Signifie que les expéditeurs doivent indiquer les noms de domaine complets
readme_directory = no                                    # Indique qu'il n'existe pas de fichiers README décrivant le fonctionnement d'un sous-système ou d'une fonctionnalité spécifique de Postfix.
compatibility_level = 2                                  # Sécurité pour que les paramètres par défaut soient compatibles après une mise à niveau vers une version plus récente de Postfix

# SSL - Security
smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem                   # Fichier contenant le certificat RSA du serveur SMTP de Postfix au format PEM
smtpd_tls_key_file=/etc/ssl/private/ssl-cert-snakeoil.key                  # Fichier avec la clé privée RSA du serveur SMTP de Postfix
smtpd_use_tls=yes                                                          # Utilisation de TLS (protocole de sécurité)
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache    # Fichier contenant le cache de la session TLS du client SMTP de Postfix
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache      # Fichier contenant le cache de la session TLS du serveur SMTP de Postfix

# SASL
smtpd_sasl_type = dovecot                      # Type de plug-in SASL que le serveur SMTP de Postfix va utiliser pour l'authentification
smtpd_sasl_path = private/auth                 #  Indique les informations d'implémentation que le serveur SMTP Postfix transmet à au plug-in SASL
smtpd_sasl_auth_enable = yes                   # Active l'authentification SASL dans le serveur SMTP Postfix
smtpd_tls_security_level = may                 # Annoncer la prise en charge de STARTTLS aux clients SMTP distants
smtpd_tls_auth_only = yes                      # Annoncez et accepte l'authentification SASL sur des connexions non cryptées
smtpd_recipient_restrictions = permit_mynetworks permit_sasl_authenticated reject_unauth_destination     # Restrictions facultatives

# Main config
smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination  # Restrictions d'accès pour le contrôle des relais de messages du le serveur SMTP Postfix
myhostname = mail.l2-1.ephec-ti.be                                                               # Le nom d'hôte du système de mail
mydomain = l2-1.ephec-ti.be                                                                      # Le nom de domaine du système de messagerie
alias_maps = hash:/etc/aliases                                                                   # Bases de données d'alias utilisées pour la livraison locale
alias_database = hash:/etc/aliases                                                               # Bases de données d'alias pour la livraison locale
myorigin = l2-1.ephec-ti.be                                                                      # Le nom de domaine d'où provient le mail posté localement
mydestination = $myhostname, localhost.localdomain, localhost.l2-1.ephec-ti.be, localhost        # Liste des domaines qui sont livrés via le transport de livraison
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128                                        # Liste des clients SMTP distants "de confiance"
mailbox_size_limit = 0                                                                           # Taille maximale de toutes les boîtes mails individuelles locales
recipient_delimiter = +                                                                          # Caractères qui séparent une partie locale d'adresse électronique, un nom d'utilisateur de son extension.
inet_interfaces = all                                                                            # Adresses d'interface réseau sur lesquelles ce système de messagerie reçoit le courrier
inet_protocols = all                                                                             # Protocoles que Postfix tentera d'utiliser lorsqu'il établit des connexions
virtual_mailbox_domains = mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf                    # Destination finale pour la liste de domaines spécifiée
virtual_mailbox_base = /var/mail/vhosts                                                          # Un préfixe que l'agent de livraison virtuel ajoute en préambule à tous les noms de chemin
virtual_mailbox_maps = mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf                          # Tables avec toutes les adresses valides dans les domaines
virtual_minimum_uid = 100                                                                        # La valeur minimale de l'ID utilisateur que l'agent de livraison virtuel accepte
virtual_uid_maps = static:5000                                                                   # Tables avec l'ID utilisateur par bénéficiaire
virtual_gid_maps = static:5000                                                                   # Tables avec l'ID de groupe par bénéficiaire 
smtp_generic_maps = hash:/etc/postfix/generic                                                    # Tables qui effectuent la réécriture d'adresses dans le client SMTP Postfix
```
</details>
 
### master.cf

Le fichier `master.cf` contient les configurations des process de Postfix. Il définit comment un programme client se connecte à un service, et quel programme démon s'exécute lorsqu'un service est demandé.[*](http://www.postfix.org/master.5.html#:~:text=The%20master.cf%20configuration%20file,or%20more%20units%20of%20time.)
Tous les services sont définis dans le master.cf indiquant quand et comment ils seront exécutés, ceci est nécessaire afin d'avoir un système d'envoi de mail efficace. [*](https://www.youtube.com/watch?v=9BjC_y_zkm8&ab_channel=networknutsdotnet)

Dans ce fichier, le type de service (inet, fifo ou unix) indique le type de transport. `inet` signifie que le service sera accessible aux clients extérieurs, `fifo` et `unix` indique que le service sera utilisé par notre machine et non pas par un client extérieur. 
 
`private` indique si un service peut être utilisé seulement par Postfix (y) ou non (n), si un service est de type `inet`, il est obligatoirement `n` en private car il fonctionne sur des machines client. 
 
`unpriv` signifie que le service sera exécuté en utilisant un utilisateur normal Postfix s'il est en `y` (yes), s'il est en `n` (no), cela signifie que le service a besoin de root pour s'exécuter.
 
`wakeup` indique à quelle intervalle le service à besoin de s'exécuter à nouveau (en seconde).

`maxproc` definit la limite du nombre de processus qui peuvent être appelés simultanément (0 = pas de limite).


<details>
 
```
# Do not forget to execute "postfix reload" after editing this file.
#
# ==========================================================================
# service type  private unpriv  chroot  wakeup  maxproc command + args
# ==========================================================================
smtp      inet  n       -       y       -       -       smtpd -o content_filter=spamassassin     # Configuration de spamassassin
submission inet n       -       y       -       -       smtpd         # Envoyer des mails depuis l'extérieur
pickup    unix  n       -       y       60      1       pickup        # Attend les indications qu'un nouveau courrier a été déposé dans le répertoire maildrop
cleanup   unix  n       -       y       -       0       cleanup       # Insère dans la dans la file d'attente le courrier entrant, et informe le gestionnaire de la file d'attente de son arrivée
qmgr      unix  n       -       n       300     1       qmgr          # Attend l'arrivée du courrier entrant et prend des dispositions pour sa livraison via les processus de livraison Postfix
tlsmgr    unix  -       -       y       1000?   1       tlsmgr        # Gère les caches de session TLS de Postfix
rewrite   unix  -       -       y       -       -       trivial-rewrite  # Réécrit une adresse en format standard, selon le contexte de réécriture de l'adresse.
bounce    unix  -       -       y       -       0       bounce        # Maintient les logs par message avec des informations sur le status de livraison 
defer     unix  -       -       y       -       0       bounce        # Maintient un enregistrement des tentatives de livraison echouées et génère les avis de non-livraison
trace     unix  -       -       y       -       0       bounce        # Maintient un enregistrement des livraisons de message et produit un rapport de livraison
verify    unix  -       -       y       -       1       verify        # Maintient un registre des adresses des destinataires qui sont livrables ou non livrables
flush     unix  n       -       y       1000?   0       flush         # Maintient un enregistrement du courrier différé par destination
proxymap  unix  -       -       n       -       -       proxymap      # Fournit un service de consultation de table en lecture seule aux processus Postfix
proxywrite unix -       -       n       -       1       proxymap      # Fournit un service de consultation de table en écriture aux processus Postfix
smtp      unix  -       -       y       -       -       smtp          # Traite les demandes de livraison provenant du gestionnaire de file d'attente
relay     unix  -       -       y       -       -       smtp
        -o syslog_name=postfix/$service_name
showq     unix  n       -       y       -       -       showq         # Rapporte l'état de la file d'attente du mail Postfix
error     unix  -       -       y       -       -       error         # Diffère tous les destinataires dans la demande de livraison en utilisant les l'information "next-hop" comme raison de la non-livraison
retry     unix  -       -       y       -       -       error         # 
discard   unix  -       -       y       -       -       discard       # Spécifie un fichier de file d'attente, une adresse d'expéditeur qui est traitée comme la raison du rejet du courrier
local     unix  -       n       n       -       -       local         # Met à jour les fichiers de la file d'attente et marque les destinataires comme terminés
virtual   unix  -       n       n       -       -       virtual
lmtp      unix  -       -       y       -       -       lmtp          # 
anvil     unix  -       -       y       -       1       anvil         # Maintient des statistiques sur le nombre de connexions des clients ou le taux de demandes des clients
scache    unix  -       -       y       -       1       scache        # Maintient un cache multi-connexion partagé

maildrop  unix  -       n       n       -       -       pipe
  flags=DRhu user=vmail argv=/usr/bin/maildrop -d ${recipient}

uucp      unix  -       n       n       -       -       pipe
  flags=Fqhu user=uucp argv=uux -r -n -z -a$sender - $nexthop!rmail ($recipient)

ifmail    unix  -       n       n       -       -       pipe
  flags=F user=ftn argv=/usr/lib/ifmail/ifmail -r $nexthop ($recipient)
bsmtp     unix  -       n       n       -       -       pipe
  flags=Fq. user=bsmtp argv=/usr/lib/bsmtp/bsmtp -t$nexthop -f$sender $recipient
scalemail-backend unix  -       n       n       -       2       pipe
  flags=R user=scalemail argv=/usr/lib/scalemail/bin/scalemail-store ${nexthop} ${user} ${extension}
mailman   unix  -       n       n       -       -       pipe
  flags=FR user=list argv=/usr/lib/mailman/bin/postfix-to-mailman.py
  ${nexthop} ${user}
spamassassin unix -     n       n       -       -       pipe
        user=spamd argv=/usr/bin/spamc -f -e
        /usr/sbin/sendmail -oi -f ${sender} ${recipient}
```
 
</details>
 
### generic
 
Ce qui suit montre un mappage générique avec un fichier indexé. Lorsque le courrier est envoyé à un hôte distant via SMTP, cela remplace root@l2-1.ephec-ti.be par son adresse électronique `no-reply@l2-1.ephec-ti.be`.
 
<details>
 
```
root@mail   no-reply@l2-1.ephec-ti.be
@mail       no-reply@l2-1.ephec-ti.be
```
 
</details>
 

### mysql-virtual-mailbox-domains.cf
 
Ce fichier permet à Postfix de faire une requête vers notre base de données afin d'obtenir le nom de notre domaine (l2-1.ephec-ti.be).
 
<details>
 
```
user = mailUser                # Spécifier l'utilisateur 
password = ******              # Indiquer le mot de passe
hosts = 127.0.0.1              
dbname = maildb                # Indiquer le nom de la DB
query = SELECT 1 FROM virtual_domains WHERE name='%s'      # Requête 
```
 
</details>
 

### mysql-virtual-mailbox-maps.cf
 
Ce fichier permet à Postfix de faire une requête vers notre base de données afin d'obtenir les adresses mail s'y trouvant.
 
<details>
 
```
user = mailUser                # Spécifier l'utilisateur 
password = ******              # Indiquer le mot de passe
hosts = 127.0.0.1              
dbname = maildb                # Indiquer le nom de la DB
query = SELECT maildir FROM virtual_users WHERE email='%s'    # Requête
```
 
</details>
 

## Dovecot

Comme dit précédemment, le répertoire Dovecot contient sa propre configuration, on y retrouve donc les fichiers : `dovecot.conf`,`10-master.conf`, `10-auth.conf`, `10-mail.conf`, `10-ssl.conf`, `20-lmtp.conf`, `auth-sql.conf.ext`, `dovecot-sql.conf.ext` et `default.sieve`.

### dovecot.conf
 
Peu de commandes se trouvent dans ce fichiers car elles sont toutes écrites dans les fichiers de configurations indiqués à la suite des `!include`, ceci est fait afin de faciliter la lisibilité des configurations.[*](https://doc.dovecot.org/configuration_manual/config_file/)
 
<details>
 
```
# Dovecot configuration file

!include_try /usr/share/dovecot/protocols.d/*.protocol      # Reprend tous les fichiers de protocol du répertoire "/usr/share/dovecot/protocols.d"
!include conf.d/*.conf                                      # Reprend tous les fichiers de configurations du répertoire "/etc/dovecot/conf.d"
!include_try local.conf
```
 
</details>
 

### 10-auth.conf

Ce fichier permet l'authentification à la base de données avec des utilisateurs virtuels. Le mécanisme d'authentification le plus simple est **PLAIN**. Le client envoie simplement le mot de passe non chiffré à Dovecot. Tous les clients prennent en charge le mécanisme PLAIN, mais il y a évidemment le problème que toute personne écoutant sur le réseau peut voler le mot de passe. Le mécanisme **LOGIN** est utilisé uniquement par les serveurs SMTP pour permettre aux clients Outlook d'effectuer l'authentification SMTP. 
 
De plus la commande `disable_plaintext_auth = yes` protège le mot de passe en texte clair même contre les attaques man-in-the-middle.
 
<details>
 
```
# Authentication process

disable_plaintext_auth = yes         # Garantir que le mot de passe est protégé contre les écoutes clandestines
auth_mechanisms = plain login
!include auth-sql.conf.ext           # Reprend le fichier de configurations "auth-sql.conf.ext" permettant
```
 
</details>
 

### 10-mail.conf

Ce fichier permet de choisir la boîte mail que l'on souhaite utiliser (maildir ou mbox), on y crée les différentes boîtes que l'on souhaite avoir : brouillon, corbeille et envoyés. 
 
<details>
 
```
# Mailbox locations and namespaces

mail_location = maildir:/var/mail/vhosts/%d/%n     # Spécifie la location de notre boîte mail

namespace inbox {                                  # Création des différentes boîtes (brouillon, envoyés et corbeille)
  inbox = yes
  separator = /

  mailbox "Drafts" {
    auto = subscribe                               # Création et abonnement automatique
    special_use = \Drafts
  }
  mailbox "Sent" {
    auto = subscribe
    special_use = \Sent
  }
  mailbox "Trash" {
    auto = subscribe
    special_use = \Trash
  }
}
  
mail_privileged_group = mail                        # Moyen standard de verrouiller une mbox
```
 
</details>
 

### 10-master.conf

Ce fichier sert à faire le lien entre Dovecot et Postfix. 
 
<details>
 
```
service auth {
  # Postfix smtp-auth
  unix_listener /var/spool/postfix/private/auth {
    mode = 0666
    user = postfix
    group = postfix
  }
}

```
 
</details>
 

### 10-ssl.conf
 
Ce fichier contient les principaux paramètres SSL et spécifie où se situe le certificat ainsi que la clé SSL. 
 
<details>
 
```
# SSL settings

ssl = yes                                     # Activation de SSL / TLS
ssl_cert = </etc/ssl/certs/mailserver.pem     # Spécifie le certificat SSL qui sera utilisé
ssl_key = </etc/ssl/private/mailserver.pem    # Spécifie la clé SSL qui sera utilisée
ssl_client_ca_dir = /etc/ssl/certs            # Utilisation des autorités de certification système par défaut pour les connexions sortantes
```
 
</details>
 

### 20-lmtp.conf

LMTP est un processus de longue durée démarré par le processus maître de Dovecot. On utilise la technologie de filtrage au niveau du serveur pour filtrer les courriers grâce à la technologie Sieve.
 
<details>
 
```
# LMTP specific settings

protocol lmtp {                          # Les extensions gérées par lmtp
  mail_plugins = $mail_plugins sieve     # Activer le module sieve de LMTP
}
```
 
</details>
 

### auth-sql.conf.ext

Ce fichier permet l'authentification des utilisateurs SQL.
 
<details>
 
```
# Authentication for SQL users. Included from 10-auth.conf.

passdb { 
  driver = sql                                       # Type de base de données
  args = /etc/dovecot/dovecot-sql.conf.ext           # Chemin pour le fichier de configuration SQL
}

userdb {
  driver = static
  args = uid=vhosts gid=vhosts home=/var/mail/vhosts/%d/%n
}
```
 
</details>
 
 
### dovecot-sql.conf.ext
 
Il indique à Dovecot comment accéder à la base de données et où trouver les informations sur les utilisateurs et comptes de messagerie.
 
<details>
 
```
driver = mysql                                                                       # Type de base de données
connect = host=127.0.0.1 dbname=maildb user=mailUser password=root                   # Connection à la base de données
default_pass_scheme = SHA512-CRYPT                                                   # Préciser le format de cryptage utilisé
password_query = SELECT email as user, password FROM virtual_users WHERE email='%u'  # Permet de récupérer les emails et mots de passe 
```
</details>
 

### default.sieve

Création d'une règle globale qui déplace automatiquement les courriels indésirables de la boîte de réception vers le dossier indésirable SPAMs. X-Spam-Flag est ajouté par spamassassin et amavis par le serveur MTA. 

<details>
 
```
require ["fileinto", "mailbox"];

if header :contains "X-Spam-Flag" "YES" {
        fileinto :create "Spam";
}
```
 
</details>
 

## Base de données

### Création de la db et des tables

On va tout d'abord créer une base de données afin d'y introduire les emails des futurs utilisateurs.
 
<details>
 
```sql
create database maildb;       # Création de la DB

GRANT ALL PRIVILEGES ON maildb.* to 'mailUser'@'localhost' identified by 'root';  # Donner tous les privilèges à l'utilisateur

FLUSH PRIVILEGES;             # Recharger les privilèges

use maildb;

CREATE TABLE `virtual_domains` (     # Création de la table virtual domains avec id et nom
`id` INT NOT NULL AUTO_INCREMENT,
`name` VARCHAR(50) NOT NULL,
PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `virtual_users` (       # Création de la table virtual users avec id, id du domaine, mot de passe, email, répertoire mail
`id` INT NOT NULL AUTO_INCREMENT,
`domain_id` INT NOT NULL,
`password` VARCHAR(106) NOT NULL,
`email` VARCHAR(120) NOT NULL,
`maildir` VARCHAR(120) NOT NULL,
PRIMARY KEY (`id`),
UNIQUE KEY `email` (`email`),
FOREIGN KEY (domain_id) REFERENCES virtual_domains(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
 
</details>
 
### Ajout des utilisateurs dans la DB

On commence par insérer un id et nom de domaine (il n'y en aura qu'un dans ce projet). Ensuite on crée au fur et à mesure chaque utilisateurs. Ici les mots de passe sont remplacés par ****** afin de ne pas les dévoiler, il est aussi important de savoir que tous les mots de passe de la base de données sont cryptés.
 
<details>
 
```sql 
INSERT INTO `maildb`.`virtual_domains`
(`id` ,`name`)
VALUES
('1', 'l2-1.ephec-ti.be');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('1', '1', ENCRYPT(*****, CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'ikram@l2-1.ephec-ti.be', 'l2-1.ephec-ti.be/ikram/');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('2', '1', ENCRYPT(*****, CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'julie@l2-1.ephec-ti.be', 'l2-1.ephec-ti.be/julie/');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('3', '1', ENCRYPT(*****, CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'clem@l2-1.ephec-ti.be', 'l2-1.ephec-ti.be/clem/');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('4', '1', ENCRYPT(*****, CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'b2b@l2-1.ephec-ti.be', 'l2-1.ephec-ti.be/b2b/');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('5', '1', ENCRYPT(*****, CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'contact@l2-1.ephec-ti.be', 'l2-1.ephec-ti.be/contact/');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('6', '1', ENCRYPT(*****, CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'atelier@l2-1.ephec-ti.be', 'l2-1.ephec-ti.be/atelier/');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('7', '1', ENCRYPT(*****, CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'commerciaux@l2-1.ephec-ti.be', 'l2-1.ephec-ti.be/commerciaux/');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('8', '1', ENCRYPT(*****, CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'comptabilite@l2-1.ephec-ti.be', 'l2-1.ephec-ti.be/comptabilite/'); 

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('9', '1', ENCRYPT(*****, CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'direction@l2-1.ephec-ti.be', 'l2-1.ephec-ti.be/direction/');
```
