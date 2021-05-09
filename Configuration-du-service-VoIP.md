# Configuration

## Etat de fonctionnement

Toutes les fonctionnalités ont été configurées (cfr [[étapes|https://github.com/indigoua2/ServicesRSX/wiki/Analyse-du-service-DNS]]).
# Configuration



### Fonctionnalités qui fonctionnent :

- [ ] Installation d'Asterisk
- [ ] Fichiers des configurations sont réalisés
- [ ] Implémentation d'un docker-compose
- [ ] Communications
   - [ ] Implémentation d'un identifiant SIP pour chaque poste
   - [ ] Tous les départements peuvent joindre les autres départements
   - [ ] Directeur et secrétaire peuvent joindre tout le monde
   - [ ] Appel vers directeur sont rédirigés vers secrétaire 
   - [ ] Appel extérieur aboutit sur secrétaire
   - [ ] Tous les employés disposent d'une boite vocale
   - [ ] Directeur, secrétaire, commerciaux et comptables peuvent joindre l'extérieur



</details>



## Fichiers de configuration
	

### Organisation des fichiers
Les fichiers de configuration pour ce service se trouvent dans les répertoires [DMZ](https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ).

Ils sont organisés de la manière suivante : 
* Les fichiers de configuration du **_VOIP_** se retrouvent dans le répertoire **_DMZ_**.
   1. Le fichier **extensions.conf** contient la configuration du diaplan
   2. Le fichier **sip.conf** est le fichier dans lequel nous définissions le fonctionnement du protocole SIP, en d'autres mots, la configuration générale de sip.
   3. Le fichier **features.conf** contient diaplan pour les méthodes supplémentaires comme les transferts, parking d'appels, enregistrement des appels à la demande...
   4.  Le fichier **users.conf** contient la configuration générale des utilisateurs
   5. Le fichier **voicemail.conf** contient la configuration pour les utilisateurs.

### Fichiers pour le SOA-EXTERNE





```shell	

        
```


### Fichiers de zones
Nous avons crée le fichier de zone `l2-1.ephec-ti.be`.


```shell
$ORIGIN l2-1.ephec-ti.be.
$TTL 86400
@               IN     SOA      ns.l2-1.ephec-ti.be.     contact.l2-1.ephec-ti.be. (
                               	2001062501 ; serial
                                21600      ; refresh after 6 hours
                                3600       ; retry after 1 hour
                                1209600     ; expire after 1 week
                                86400)    ; minimum TTL of 1 day
	IN     NS              ns.l2-1.ephec-ti.be.
ns      IN      A              135.125.101.200

	IN	MX	10	mail ; Voir explication MAIL juste en-dessous
; RR pour service WEB
b2b     IN      A              135.125.101.200
www	IN      A              135.125.101.200

; RR pour service MAIL
mail	IN	A	       135.125.101.200
smtp	IN	CNAME	       mail

; RR pour service VOIP
sip	IN      A              135.125.101.200
_sip._tcp 	SRV     0       0       5060        sip
_sip._udp	SRV     0       0       5060        sip
``` 

Comme il est indiqué précédemment, nous avons plusieurs Ressource Records, un par service.
Pour la plupart d'entre, le RR sont de type A qui indique tout simplement l'adresse IPv4 du service indiqué.

Pour les explications pour le serveur MAIL, quelques explications intéressantes : 
> La répartition des courriers n'est pas égale, mais des priorités doivent être fixées. Le serveur dont le numéro est le plus bas a la plus haute priorité et c'est donc vers lui que la première tentative est dirigée. S'il n'est pas disponible, le serveur suivant ayant la valeur la plus basse sera choisi.
> Dans notre cas, nous ne disposons actuellement que d'un seul serveur.




***


Après avoir créé / modifié tous ces fichiers, il est maintenant possible de lancer le service bind en mode soa grâce à la commande suivante :

```shell

```
</details>

