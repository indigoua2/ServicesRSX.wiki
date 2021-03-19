## Division des VPS

Nous avons décidé de séparer les différents services dans nos VPS correspondants. Tous les services qui ne doivent pas être accessibles depuis l'extérieur sont regroupés dans un même VPS.

Concernant les autres services, ils seront répartis sur les 2 autres VPS.

### Répartition

<details>
<pre>
VPS-clémentine : TEST
VPS-julie : Zone DMZ.
VPS-ikram : Zone INTERNE + les clients 
</pre>
</details>

## Schémas

### SCHÉMA LOGIQUE

Voici un premier schéma logique de notre réseau.

![](https://github.com/clementinesacre/AdminReseauxII/blob/main/img/schema_infrastructurev7.png)

Il y a plusieurs zones.

### Zones

- Zone [INTERNE](#interne)
- Zone [DMZ](#dmz)
- Zone [ENTREPRISE](#entreprise)

#### Interne

Cette zone est la zone sécurisée, dans laquelle on retrouve tous les services internes à l'entreprise ainsi que les données qualifiées comme "sensibles".

Dans cette zone on retrouve : 
* Le **_SOA Interne_** qui est le responsable de toutes les informations concernant la zone.
* Le site web **_ERP_** uniquement accessible sur le réseau interne.
* Le **_Resolveur_** qui est le serveur qui se charge de répondre aux requêtes récursives des clients.
* La **_Base de donnée_** contenant les données sensibles. Elle ne sera accessible que par les serveurs web et elle ne doit **JAMAIS** être disponible depuis l'Internet !

  > Configuration du `firewall` pour que seules les requêtes venant de notre serveur web puissent accéder à notre base de données.

#### DMZ
 
Cette zone est la zone dite "DMZ" et elle contient tous les services qui sont accessibles aussi bien depuis l'extérieur que l'intérieur.

Dans cette zone on retrouve : 
* Le **_SOA Externe_** qui est le responsable de toutes les informations concernant la zone.
* Les sites web tels que **_b2b.woodytoys.be_** ET **_www.woodytoys.be_**, ils doivent être accessibles depuis le réseau externe.
* Le service **_Mail_** ET **_VoIP_** .

#### Entreprise

Cette zone est la zone 'Entreprise' et qui contient plusieurs sous-réseaux.

Chaque sous-réseau contient une adresse IP et il aura accès à la zone interne ainsi que externe.

**RÉPARTITION**

1. Atelier avec IP : `192.168.1.0`
2. Direction avec IP : `192.168.2.0`
3. Commerciaux avec IP : `192.168.3.0` 
4. Comptabilité avec IP : `192.168.4.0`
5. Secretaria avec IP : `192.168.5.0`

### SCHÉMA PRATIQUE

![](https://github.com/clementinesacre/AdminReseauxII/blob/main/img/schema_reseauv5.png)

Dans un premier temps, chaque VPS est sécurisé avec **Fail2Ban** et **UFW** (pour plus d'informations [Fail2Ban et UFW](https://github.com/clementinesacre/AdminReseauxII/wiki/Sécurisation-du-prototype))

Comme indiqué précédemment, nos VPS sont divisés comme suit : 
* Le VPS-IKRAM est la zone dite 'INTERNE' et contient les différents services tels que SOA-INT, ERP et RESOLVER. Elle représente également les différents postes utilisateurs.

* Le VPS-JULIE est la zone dite 'DMZ' et contient les services accessibles depuis l'extérieur tels que le SOA-EXT, WEB, VOIP et MAIL.

Les ports exposés par les VPS sont indiqués dans le schéma précédent.

### Configuration transposable

Afin de rendre la portabilité possible pour ce projet, il doit être configuré de la manière la plus proche possible de celle d'un réseau dans la vie réelle.

Nous sommes conscientes qu'il s'agit d'un projet qui sera testé qu'en local ce qui provoquera quelques problèmes lors de l'implémentation sur du vrai matériel. La non utilisation du vrai matériel est déjà une grande différence à tenir en compte.

Dans notre réseau, chaque service se trouvera sur un VPS différent, contrairement au réseau réel où cela ne doit pas être forcément le cas, il se peut que des services soient regroupés sur le même hôte et que sur nos VPS ils soient séparés.
De plus, il faut faire très attention à ce que les différents services à implémenter soient autonomes afin de pouvoir les mettre facilement en place sur le réseau de l'entreprise et ce, sans devoir modifier (et si oui, alors très peu) les fichiers de configuration proposés.

En résumé, il serait possible de transposer les configurations vers l'entreprise.
Pour cela, nous proposons les différents fichiers de configuration sur notre repository GitHub et chaque fichier de configuration se trouve à l'intérieur de son dossier correspondant.

Chaque dossier est propre à chaque service, ce qui provoque que l'entièreté de nos services peuvent être transposables (en étant conscient des petits changements à devoir faire) puisque les fichiers de configuration seront déjà réalisés et testés en local, ce qui indique qu'il ne devrait pas y avoir de problème pour les transposer dans l'entreprise.

> Il est important de comprendre les configurations réalisées pour les différents services et de respecter la documentation fournie.

<h6>Toutes les sources peuvent être retrouvées [[ici|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-prototype]].</h6>