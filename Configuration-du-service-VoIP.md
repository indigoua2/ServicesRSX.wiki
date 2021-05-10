# Configuration

## Etat de fonctionnement

Toutes les fonctionnalités ont été configurées (cfr [[étapes|https://github.com/indigoua2/ServicesRSX/wiki/Analyse-du-service-DNS]]).
# Configuration



### Fonctionnalités qui fonctionnent :

- [X] Installation d'Asterisk
- [X] Fichiers des configurations sont réalisés
- [X] Implémentation d'un docker-compose
- [X] Communications
   - [X] Implémentation d'un identifiant SIP pour chaque poste
   - [X] Tous les départements peuvent joindre les autres départements
   - [X] Directeur et secrétaire peuvent joindre tout le monde
   - [X] Appel vers directeur sont rédirigés vers secrétaire 
   - [X] Appel extérieur aboutit sur secrétaire
   - [X] Tous les employés disposent d'une boite vocale
   - [X] Directeur, secrétaire, commerciaux et comptables peuvent joindre l'extérieur





## Fichiers de configuration
	
Important : Voir [Documentation](https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-VoIP) pour modifier les fichiers.

### Organisation des fichiers
Les fichiers de configuration pour ce service se trouvent dans le répertoire [VOIP](https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ/VOIP/fichiers).

Ils sont organisés de la manière suivante : 
* Les fichiers de configuration du **_VOIP_** se retrouvent dans le répertoire **_DMZ_**.
   1. Le fichier **extensions.conf** contient la configuration du diaplan
   2. Le fichier **sip.conf** est le fichier dans lequel nous définissions le fonctionnement du protocole SIP, en d'autres mots, la configuration générale de sip.
   3. Le fichier **features.conf** contient diaplan pour les méthodes supplémentaires comme les transferts, parking d'appels, enregistrement des appels à la demande...
   4.  Le fichier **users.conf** contient la configuration générale des utilisateurs
   5. Le fichier **voicemail.conf** contient la configuration pour les utilisateurs.

### Fichiers pour la VOIP

Lors de l'installation d'Asterisk, plusieurs fichiers se créent avec une grande quantité de commentaire.
En tant qu'utilisateur il n'y a 5 fichiers réellement utiles.

D'abord le fichier `users.conf` dans lequel nous allons configurer les différents utilisateurs et leurs numéros.

```conf	
[template](!)              ; Nom du template . Le « ! » indique qu’il s’agit d’un Template
type=friend                        ; Type d'objet SIP (friend = utilisateur)
host=dynamic                       ; L’utilisateur n’est pas associé à une IP fixe
dtmfmode=rfc2833                   ; Mode DTMF
disallow=all                       ; Interdit tous les codecs
allow=h264                      ; Autorise le codec ulaw
nat=yes                          ; L'utilisateur ne se trouve pas derrière un NAT
hassip=yes                         ; L’utilisateur possède un compte SIP
hasiax=no                          ; L’utilisateur ne possède pas de compte iax
callwaiting = yes                  ; L’utilisateur peut mettre des appels en attente
transfer=yes                       ; L’utilisateur peut transférer des appels
canpark=yes                        ; L’utilisateur peut mettre des appels dans le parking
hasvoicemail=yes                   ; L’utilisateur possède une boîte vocale
qualify=yes
threewaycalling=yes

[100](template)        ; Numéro SIP et Template utilisé
fullname = Directeur           ; Nom complet de l'utilisateur us
username = directeur           ; Nom d'utilisateur
secret=XXXX                ; Mot de passe
mailbox = 100                  ; N° de boîte vocale
context=Direction                 ; Contexte de l’utilisateur

[105](template)
fullname = Secretaire
username = secretaire
secret = XXXX
mailbox = 105
context = Direction

...
```
Comme vous pouvez le voir ci-dessus, nous utilisons un template pour les différents utilisateurs. Nous attribuons un nom, un mot de passe et et un numéro à chaque utilisateur ainsi qu'une boîte vocale.

Puis, nous avons le fichier `extensions.conf` qui permet le `routage` des appels en fonction des utilisateurs. 

```conf
[Atelier]

exten => _4[0-8]X,1,Dial(SIP/${EXTEN}, 40,t)
exten => _4[0-8]X,2,Voicemail(${EXTEN}@Atelier_boite)

[Commerciaux]
...
```

Comme dit précédemment, cette étape nous permet de router les différents appels entre les utilisateurs. De plus, il facilite les communications puisque tout est ordonné et structuré en fonction des utilisateurs.

L'implémentation du fichier `sip.conf`, il est complétement nécessaire à l'utilisation de la VOIP. C'est l'un des fichiers de configuration les plus importants, car c'est là que vous définissez le fonctionnement du protocole SIP (à la fois pour définir les utilisateurs qui se connectent à notre Asterisk et pour définir les autres serveurs auxquels se connecter).

```conf
[general]
language=fr
udpbindaddr=0.0.0.0     ; Ecoute UDP sur toutes les interfaces sur le port
tcpenable=yes           ; Activer connexions TCP
tcpbindaddr=0.0.0.0     ; Ecoute TCP sur toutes les interfaces sur le port
context=incoming
allowguest=yes          ; autorise les appels depuis un autre domain
srvlookup=yes           ; Activer la recherche DNS pour les appels sortants
externip=135.125.101.200  ; Adresse IP du VPS
localnet= 135.125.101.200
bindport=5060
videosupport = yes
```

La boite vocale est aussi indispensable et pour l'implémenter il suffit de créer le fichier `voicemail.conf` permettant la configuration de la messagerie vocale d'Astérisk. Chaque poste utilisateur doit contenir une messagerie vocale. 
Il suffit de suivre le modèle suivant :

```conf
[general]
maxmsg=100          ; Nombre max de message sur la Voicemail. Si elle est pleine, il n'est pas possible de rajouter des messages
maxsecs=0           ; Durée max d'un message. "0" = pas de limite
minsecs=2           ; Durée minimum d'un message
maxlogins=3         ; Nombre max d'erreur de login
review=no           ; Permet à l'appelant de réécouter son message avant de le transmettre à la Voicmail. Accessible en terminant le message par #
saycid=no           ; Dicte le numéro de l'appelant avant de jouer le message qu'il a laissé

[Direction_boite]
100 => XXXX, Direction #Par poste, on donne un mot de passe pour accéder à sa boite vocale

...
```

Pour ce qui concerne le fichier `features.conf`, il est nécessaire pour différentes fonctionnalité supplémentaires comme le transfer.

```conf
[featuremap]
blindxfer => **                ; Blind transfer  (default is #) -- Make sure to set the T and/or t option in the Dial() or Queue() app call!
atxfer => ##                  ; Attended transfer  -- Make sure to set the T and/or t option in the Dial() or Queue()  app call!
```

Après avoir créé / modifié tous ces fichiers, il est maintenant possible de lancer le service asterisk grâce à la commande suivante :

```shell
voip# service asterisk start
```


