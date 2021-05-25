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

Toute la configuration se trouve dans le répertoire MAIL, dans celui-ci on trouve notamment le `Dockerfile` ainsi que 2 autres répertoires : Postfix et Dovecot.

### Postfix

### Dovecot