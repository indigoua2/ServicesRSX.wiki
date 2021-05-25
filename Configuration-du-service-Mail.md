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

smtpd_banner = $myhostname ESMTP $mail_name (Ubuntu)     # The text that follows the 220 status code in the SMTP greeting banner         
biff = no                                                # If yes, get a "new mail" notifications with the command "biff y"
append_dot_mydomain = no                                 # Senders have to specify full domain names
readme_directory = no                                    # Specify that there is no README files that describe how to operate a specific Postfix subsystem or feature
compatibility_level = 2                                  # A safety net for compatible default settings after an upgrade to a newer Postfix version

# SSL - Security
smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem                   # File with the Postfix SMTP server RSA certificate in PEM format
smtpd_tls_key_file=/etc/ssl/private/ssl-cert-snakeoil.key                  # File with the Postfix SMTP server RSA private key
smtpd_use_tls=yes                                                          # Use of TLS (security protocol)
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache    # File containing the Postfix SMTP client TLS session cache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache      # File containing the Postfix SMTP server TLS session cache

# SASL
smtpd_sasl_type = dovecot                      # SASL plug-in type that the Postfix SMTP server should use for authentication
smtpd_sasl_path = private/auth                 # Specific information that the Postfix SMTP server passes through to the SASL plug-in
smtpd_sasl_auth_enable = yes                   # Enable SASL authentication in the Postfix SMTP server
smtpd_tls_security_level = may                 # Announce STARTTLS support to remote SMTP clients, but do not require that clients use TLS encryption
smtpd_tls_auth_only = yes                      # Announce or accept SASL authentication over unencrypted connections
smtpd_recipient_restrictions = permit_mynetworks permit_sasl_authenticated reject_unauth_destination     # Optional restrictions

# Main config
smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination  # Access restrictions for mail relay 
myhostname = mail.l2-1.ephec-ti.be                                                               # The internet hostname of the mail system
mydomain = l2-1.ephec-ti.be                                                                      # The internet domain name of the mail system
alias_maps = hash:/etc/aliases                                                                   # The alias databases that are used for local delivery
alias_database = hash:/etc/aliases                                                               # The alias databases for local delivery
myorigin = l2-1.ephec-ti.be                                                                      # The domain name that locally-posted mail comes from
mydestination = $myhostname, localhost.localdomain, localhost.l2-1.ephec-ti.be, localhost        # Domains list that are delivered via the delivery transport
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128                                        # List of "trusted" remote SMTP clients
mailbox_size_limit = 0                                                                           # Maximal size of any local individual mailbox
recipient_delimiter = +                                                                          # Characters that separate an email address localpart, user name, or a .forward file name from its extension
inet_interfaces = all                                                                            # Network interface addresses that this mail system receives mail on 
inet_protocols = all                                                                             # Internet protocols Postfix will attempt to use when making or accepting connections
virtual_mailbox_domains = mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf                    # List of domains names
virtual_mailbox_base = /var/mail/vhosts                                                          # A prefix that the virtual delivery agent prepends to all pathname
virtual_mailbox_maps = mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf                          # Lookup tables with all valid addresses in the domains
virtual_minimum_uid = 100                                                                        # The minimum user ID value that the virtual delivery agent accepts
virtual_uid_maps = static:5000                                                                   # Lookup tables with the per-recipient user ID
virtual_gid_maps = static:5000                                                                   # Lookup tables with the per-recipient group ID 
smtp_generic_maps = hash:/etc/postfix/generic                                                    # Lookup tables that perform address rewriting in the Postfix SMTP client
```
</details>
 
#### master.cf

```
# Do not forget to execute "postfix reload" after editing this file.
#
# ==========================================================================
# service type  private unpriv  chroot  wakeup  maxproc command + args
#               (yes)   (yes)   (no)    (never) (100)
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
#
# ====================================================================
# Interfaces to non-Postfix software. Be sure to examine the manual
# pages of the non-Postfix software to find out what options it wants.
#
# Many of the following services use the Postfix pipe(8) delivery
# agent.  See the pipe(8) man page for information about ${recipient}
# and other message envelope options.
# ====================================================================
#
# maildrop. See the Postfix MAILDROP_README file for details.
# Also specify in main.cf: maildrop_destination_recipient_limit=1
#
maildrop  unix  -       n       n       -       -       pipe
  flags=DRhu user=vmail argv=/usr/bin/maildrop -d ${recipient}
#
# ====================================================================
#
# See the Postfix UUCP_README file for configuration details.
#
uucp      unix  -       n       n       -       -       pipe
  flags=Fqhu user=uucp argv=uux -r -n -z -a$sender - $nexthop!rmail ($recipient)
#
# Other external delivery methods.
#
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

### Dovecot