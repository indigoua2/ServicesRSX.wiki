## Etat de fonctionnement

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

## Configuration des fichiers

### Organisation des fichiers 

Toute la configuration se trouve dans le répertoire MAIL, dans celui-ci on trouve notamment le `Dockerfile` ainsi que 2 autres répertoires : Postfix et Dovecot contenant leur configuration respective.

### Postfix
 
Comme dit précédemment, le répertoire Postfix contient sa configuration, on y retrouve donc les fichiers : `main.cf`,`master.cf`, `generic`, `mysql-virtual-mailbox-maps.cf` et `mysql-virtual-mailbox-domains.cf`.

#### main.cf
Pour le main.vf, il faut configurer un nombre minimal de paramètres de configuration. Les paramètres de configuration de Postfix ressemblent aux variables du shell, avec une différence importante: la première est que Postfix ne connaît pas les guillemets comme le fait le shell UNIX.
 
Le fichier main.cf contient tous les paramètres de Postfix. Ceux-ci peuvent être affichés avec la commande `postconf`. On y retrouve la configuration de SSL / TLS (protocole cryptographique), SASL (prend en charge l'authentification) et la configuration générale. 
 
Comme indiqué dans la configuration, niveau SSl, nous utilisons un certificat et une clé privée. Pour le SASL, nous utilisons dovecot afin d'accepter l'authentification SASL mais également les connections non-cryptées sans exiger un chiffrement TLS de la part des clients.
 
Finalement la configuration principale où l'on indique notre nom de domaine, la limite de la taille de la boîte mail, tout ce qui concerne les id des groupes/utilisateurs, ...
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
 
#### master.cf

<details>
 
```
# Do not forget to execute "postfix reload" after editing this file.
#
# ==========================================================================
# service type  private unpriv  chroot  wakeup  maxproc command + args
# ==========================================================================
smtp      inet  n       -       y       -       -       smtpd -o content_filter=spamassassin
submission inet n       -       y       -       -       smtpd

pickup    unix  n       -       y       60      1       pickup
cleanup   unix  n       -       y       -       0       cleanup
qmgr      unix  n       -       n       300     1       qmgr
tlsmgr    unix  -       -       y       1000?   1       tlsmgr
rewrite   unix  -       -       y       -       -       trivial-rewrite
bounce    unix  -       -       y       -       0       bounce
defer     unix  -       -       y       -       0       bounce
trace     unix  -       -       y       -       0       bounce
verify    unix  -       -       y       -       1       verify
flush     unix  n       -       y       1000?   0       flush
proxymap  unix  -       -       n       -       -       proxymap
proxywrite unix -       -       n       -       1       proxymap
smtp      unix  -       -       y       -       -       smtp
relay     unix  -       -       y       -       -       smtp
        -o syslog_name=postfix/$service_name
showq     unix  n       -       y       -       -       showq
error     unix  -       -       y       -       -       error
retry     unix  -       -       y       -       -       error
discard   unix  -       -       y       -       -       discard
local     unix  -       n       n       -       -       local
virtual   unix  -       n       n       -       -       virtual
lmtp      unix  -       -       y       -       -       lmtp
anvil     unix  -       -       y       -       1       anvil
scache    unix  -       -       y       -       1       scache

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
 
### Dovecot