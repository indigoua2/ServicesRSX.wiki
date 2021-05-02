# Analyse du service

## Besoins techniques

### Cahier des charges

Au niveau du service téléphonique,  il faut concevoir un nouveau plan d'adressage en téléphonie IP et doit reprendre les besoins suivants !

1. L'entreprise doit être ACCESSIBLE en VoIP depuis INTERNET
  
   > Adresse de contact est [contact@woodytoys.be](https://github.com/clementinesacre/AdminReseauxII/wiki/Analyse-du-service-VoIP/_edit)
   
   > Les appels doivent passer par le secrétariat 

2. Les employés de l’entreprise doivent pouvoir communiquer entre eux mais également communiquer avec l’extérieur. Les communications identifiées sont : 

<pre>
* Ouvriers : Disposent d'un poste de téléphone IP pour l'atelier et un autre pour le hangar afin de pouvoir joindre les autres départements internes.
* Secrétaire : Dispose d'un softphone lui permettant de joindre n'importe qui.
* Comptables : Possèdent un numéro unique permettant de joindre le premier comptable disponible et d'un numéro spécifique par bureau afin de joindre aussi bien l'extérieur que l'intérieur.
* Commerciaux : Disposent de smartphones pour téléphoner en déplacement et un numéro dans le bureau pour joindre tout le monde (compris intérieur et extérieur) sauf le directeur.
* Direction : Ne peut être joindre que par le secrétariat et un numéro qui peut joindre tous les autres postes internes ainsi que l’extérieur.
</pre>

3. Tous les employés disposent d'une boîte vocale.

### Eléments techniques

* Mise en place d'un serveur VoIP
* Un plan de numérotation
* Connexion entre les différents départements
* Connexion du réseau interne vers Internet et inversement.

   > Configuration d'un PBAX qui permet de relier des lignes internes au réseau public

   > Configuration du SOA-externe afin de permettre les connexions du réseau public vers certaines lignes internes (Ajout des RR SRV dans le fichier de zone)

* Mise en place d'un firewall (Attaques par force-brute sont récurrentes) afin de sécuriser le serveur.

* Réalisation d'un système de passerelles SIP vers téléphonique classique.

## Solutions possibles

Après quelques recherches, nous avons trouvé plusieurs solutions pour la réalisation d'un serveur VoIP.

<details>
<summary><b>ASTERSIK</b></summary>
Asterisk est un framework de communication open-source qui constitue la base de nombreux systèmes PBX commerciaux et fournit les éléments de base nécessaires pour créer des solutions et des applications Asterisk personnalisées. Il est fort répandue et il est le leader sur le marché des PBX VoIP open source. Asterisk peut fonctionner sous Linux, BSD, OS X et Windows, et fonctionne avec la plupart des téléphones et softphones compatibles SIP.

Il permet la messagerie vocale, les files d'attente, les agents d'appels ainsi la distribution des appels.

</details>

<details>
<summary><b>TRIXBOX</b></summary>
Trixbox est un PBX basé sur le PBX open source Asterisk. Comme tout PBX, il permet d'interconnecter les téléphones internes d'une entreprise et de les connecter au réseau téléphonique classique. Étant un logiciel libre, il présente plusieurs avantages, comme la création de nouvelles fonctionnalités. Un élément très important est qu'il permet non seulement de se connecter à la téléphonie traditionnelle, mais qu'il offre également des services de VoIP. 

</details>

<details>
<summary><b>ISSABEL</b></summary>
Moins connu que les précédents, Issabel est un serveur de communications  qui regroupe la VoIP, le courrier électronique, la messagerie instantanée, le fax entre autres. Il dispose d'une interface Web et comprend des fonctionnalités telles qu'un logiciel de centre d'appels avec numérotation. Il est né de la migration des utilisateurs d'Elastix lorsque celle-ci a été rachetée par 3CX.

La fonctionnalité d'Issabel est basée sur des projets libres tels qu'Elastix, Asterisk, FreePBX, HylaFAX, Openfire et Postfix.

Issabel est Open Source.

</details>

| Asterisk  | Trixbox | Issabel |
| :--------------- | :--------------- | :--------------- |
| + Très populaire  | - Populaire | - Populaire |
|- Ancien |- Ancien| + Récent|
|+ Documentation | - Documentation | + Documentation|
|+ Grande Flexibilité | + Flexible | + Flexible |
|+ multifonctionnalité | | + multifonctionnalité |
|+ Open-source|+ Open-source (mais existe une version payante)|+ Open-source|
|+ Compatible | + Compatible| + Compatible|
|+ Grande communauté |||

## Solution choisie + détails

Pour le service VoIP, nous avons décidé de choisir Asterisk et ce, pour plusieurs raisons.

Asterisk est très populaire et Open-Source même s'il est vrai qu'il possède une documentation assez minimaliste si l'on compare à d'autres services qui seront utilisés dans ce projet. Malgré cela, il possède une grande communauté derrière lui et ils proposent du 'contenu' comme tutoriels et autres, ce qui permet de mieux comprendre son utilisation. Des mises à jour sont réalisées assez souvent ce qui indique qu'il est bien maintenu.

Il nous permet de créer de nouveaux utilisateurs tant au niveau VoIP qu'au niveau d'e-mails ce qui correspond à nos besoins pour le projet.

## Etapes de configuration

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

## Plan de numérotation

Chaque département est séparé dans des groupes différents ( chaque groupe possède un numéro différent ), cela nous permettra de gérer les différentes communications plus facilement.

Nous pourrons limiter les appels en fonction des besoins décrits précédemment (voir [Cahier des charges](#cahierdescharges)). Par exemple, n'importe qui voudra contacter la direction devra passer par le secrétariat.

Lorsque un utilisateur voudra acceder à sa boite vocale, il devra simplement composer le numéro 1.

| Département | Numéro |
| --------- | ------|
| **Direction**  | 100  |
| **Secrétariat**  | 105  |
| **Comptabilité**  | 200  |
| **Comptabilité** (1)  | 201  |
| **Comptabilité** (2) | 202  |
| **Service Commercial**  | 300  |
|** Commercial**  | 301  |
| **Commercial en extérieur**  | 302 |
| **Atelier**  | 400  |
| **Boite vocale**  | 1  |

L'entreprise est joignable depuis l'extérieur avec l'adresse SIP contact@l2-1.ephec-ti.be

<h6>Toutes les sources peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-VoIP]].</h6>