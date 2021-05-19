# Configuration

## Conventions et bonnes pratiques pour le repository

Pour la gestion du repository, chacune réalise les commits avec une description du changement (ajout ou suprresion) effectué . En général les commits de configuration sont faits par la personne en charge du service en question. 
Les différents fichiers sont stockés sous cette arborescence : 
 
<details>
 
```
Code
+-- img
+-- Scripts
+-- Services
    +-- DMZ
        +-- SOA-EXT
            +-- Dockerfile
            +-- l2-1.ephec-ti.be
            +-- named.conf
        +-- VOIP
            +-- fichiers
                +-- asterisk.conf
                +-- extensions.conf
                +-- features.conf
                +-- jail.conf
                +-- logger.conf
                +-- sip.conf
                +-- users.conf
                +-- voicemail.conf
            +-- Dockerfile
        +-- WEB
            +-- Dockerfile
            +-- apache2.conf
            +-- b2b.conf
            +-- b2b.php
            +-- www.ssl.conf
            +-- www.conf
            +-- www.html
        +-- docker-compose.yml
    +-- INTERNE
        +-- DB
            +-- Dockerfile
            +-- db.sql
        +-- ERP
            +-- Dockerfile
            +-- apache2.conf
            +-- index.php
            +-- intranet.conf
            +-- resolv.conf
        +-- RESOLVER
            +-- Dockerfile
            +-- named.conf
            +-- resolv.conf
        +-- SOA-INTERNE
            +-- 0.16.172.in-addr.arpa
            +-- Dockerfile
            +-- intranet.ephec-ti.be
            +-- named.conf
            +-- resolv.conf
        +-- docker-compose.yml
    +-- USER
        +-- Atelier
            +-- Dockerfile
            +-- atelier.yml
            +-- resolv.conf
        +-- Commerciaux
            +-- Dockerfile
            +-- commerciaux.yml
            +-- resolv.conf
        +-- Compta
            +-- Dockerfile
            +-- compta.yml
            +-- resolv.conf
        +-- Direction
            +-- Dockerfile
            +-- direction.yml
            +-- resolv.conf
        +-- Secretariat
            +-- Dockerfile
            +-- secretariat.yml
            +-- resolv.conf
+-- Scripts
    +-- docker-run.sh
    +-- docker-stop-ext.sh
    +-- docker-stop-int.sh
    +-- docker.sh
    +-- f2b.sh
    +-- routage.sh
    +-- ufw.sh
```

</details>

## Workflow de développement
![](https://github.com/indigoua2/ServicesRSX/blob/main/img/workflow2.png)

Pour le développement du projet nous avons d'abord commencé par faire nos configurations en local car nos VPS n'étaient pas accessible pendant quelques semaines. Une fois ce problème résolu, nous avons exporté nos configurations sur les VPS afin de continuer le reste du projet dessus.

Pour les configurations de services nous les réalisons et testons sur les VPS, nous utilisons des Dockerfile. Le déroulement est illustré  par le schéma ci-dessus : nous commençons par créer un Dockerfile, tant qu'il n'est pas fonctionnel nous le rééditons, ensuite, nous passons à la configuration qui est la tâche la plus importante de la création du service. Nous configurons le service en fonctions des critères de validation se trouvant dans l'Excel du groupe. Une fois la configuration fonctionnelle (ou pendant la configuration) nous commençons la documentation et la sécurisation du service. Quand tout ceci est terminé nous mettons les configurations sur Github puis nous présentons tout ce que nous avons réalisé afin de faire valider notre service.

Concernant l'importation des configurations sur Github, nous importons les configurations fonctionnelles sur notre repository Github manuellement. Nous n'avons rien mis sur notre Dockerhub.

## Gestion du wiki

Concernant la mise en page du wiki, afin d'avoir un accès clair, celui-ci est séparé en différentes sections (une pour chaque service et une section avancée). Chaque section possède alors ses propres pages, pour les services : analyse, configuration, documentation, sécurisation et sources. Pour la section avancée, une page correspond à une compétence avancée que nous souhaitons faire valider.

## Etat d’avancement et de fonctionnement du prototype

<table>
	<tr>
		<th></th>
		<th>DNS</th>
		<th>Web</th>
		<th>Réseau Interne</th>
		<th>Mail</th>
		<th>VoIP</th>
		<th>Prototype</th>
	</tr>
	<tr>
		<th>S1 01/02</th>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
	</tr>
	<tr>
		<th>S2 08/02</th>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>Clé ssh sur les vps : ok</td>
	</tr>
	<tr>
		<th>S3 15/02</th>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
	</tr>
	<tr>
		<th>S4 22/02</th>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>Mise en place de fail2ban et ufw : ok</td>
	</tr>
	<tr>
		<th>S5 01/03</th>
		<td>Configuration bind9 : en cours</td>
		<td>/</td>
		<td>Configuration bind9 : en cours</td>
		<td>/</td>
		<td>/</td>
		<td>Prototype schéma réseau : à vérifier</td>
	</tr>
	<tr>
		<th>S6 08/03</th>
		<td>Analyse en cours</td>
		<td>Analyse en cours</td>
		<td>Analyse en cours + Essai d’écriture d’une image : en cours</td>
		<td>Analyse en cours</td>
		<td>Analyse en cours</td>
		<td>Prototype schéma réseau : presque ok</td>
	</tr>
	<tr>
		<th>S7 15/03</th>
		<td>Finalisation et validation de l'analyse + Début de configuration du DNS</td>
		<td>Finalisation et validation de l'analyse</td>
		<td>Finalisation et validation de l'analyse + Début de configuration du DNS interne</td>
		<td>Finalisation et validation de l'analyse</td>
		<td>Finalisation et validation de l'analyse</td>
		<td>Finalisation et validation de l'analyse</td>
	</tr>
	<tr>
		<th>S8 22/03</th>
		<td>Configuration du SOA externe</td>
		<td></td>
		<td></td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
	</tr>
	<tr>
		<th>S9 29/03</th>
		<td>Partage des données pour la délégation + Présentation avancement DNS ainsi que documentation et sécurisation</td>
		<td>Création de la base de données + Implémentation du serveur web Apache2 (création des sites)</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
	</tr>
	<tr>
		<th>S10 05/04</th>
		<td>Modifications du DNS suite aux remarques + Debugging</td>
		<td>Début de l'implémentation https des sites</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
	</tr>
	<tr>
		<th>S11 12/04</th>
		<td>/</td>
		<td>Configuration du web en https</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>/</td>
	</tr>
	<tr>
		<th>S12 19/04</th>
		<td>/</td>
		<td>Configuration du web en https</td>
		<td>/</td>
		<td>Début de configuration (création DB + container Docker)</td>
		<td>Début de configuration</td>
		<td>/</td>
	</tr>
	<tr>
		<th>S13 26/04</th>
		<td>/</td>
		<td>Configuration du web en https</td>
		<td>/</td>
		<td>Configuration</td>
		<td>Configuration + réussite d'un appel</td>
		<td>Description script ufw + sécurisation</td>
	</tr>
	<tr>
		<th>S14 03/05</th>
		<td>Configuration DNSSEC</td>
		<td></td>
		<td></td>
		<td></td>
		<td>Configuration de la redirection et des appels extérieurs</td>
		<td>Mise en place du routage avec container Docker</td>
	</tr>
	<tr>
		<th>S15 10/05</th>
		<td>/</td>
		<td>/</td>
		<td>/</td>
		<td>Configuration</td>
		<td>Validation de la configuration</td>
		<td></td>
	</tr>
	<tr>
		<th>S16 17/05</th>
		<td>Configuration DNSSEC</td>
		<td>/</td>
		<td>/</td>
		<td>Configuration et sécurisation</td>
		<td>/</td>
		<td>/</td>
	</tr>
</table>

## Organisation du travail

Pour ce projet nous avons décidé de travailler majoritairement via des réunions Discord en plus des heures de TP. En effet, nous préférons configurer les services toutes ensemble afin que chacune ait une bonne compréhension de la matière, cela nous permet également de partager notre savoir sur les différents points qui, pour certaines, peuvent être plus compliqués.

Nous avons commencé le projet par l'écriture de toutes les analyses afin de pouvoir ensuite se plonger dans la configuration du réseau, ce choix a aussi été motivé par le fait que nous n'avions plus accès aux VPS pendant quelques semaines. Cet incident à fait que nous avons du commencer la configuration en local pour ensuite la transposer sur nos VPS.

Concernant les analyses des différents services, nous avons préféré rédiger celles-ci chacune individuellement car ce travail se réalise plus ou moins rapidement et la relecture des autres membres du groupe a permis la finalisation rapide de cette étape.
 
Nous réalisons au moins une réunion par semaine en plus des heures de TP afin de pouvoir avancer convenablement sur ce projet. L'étape qui nous prend le plus de temps est la configuration des différents services qui est majoritairement faites durant les réunions de groupe. 

Pour la documentation et la sécurisation des services, leur rédaction se fait également individuellement, une fois celles-ci finies, une autre personne du groupe va alors effectuer une relecture (orthographe, cohérence, ...).

Quant aux compétences avancées, nous essayons d'en réaliser le plus possible sans oublier que le plus important est d'avoir toutes les compétences de base acquises. De temps à autres, nous faisons une "pause" dans l'avancement de la configuration des services pour travailler sur des compétences avancées.

### Bilan 1 au 25/04/2021
Nous avançons assez bien dans le projet, nous avons décidé de laisser le mail de côté pour commencer la configuration de la VoIP qui nous semble plus facile. Nous continuons de faire au moins une réunion par semaine en plus du TP du lundi.
### Bilan 2 au 17/05/2021
Nous trouvons que nous avons bien avancé dans le projet, il reste juste le mail à terminer qui est une partie assez difficile pour nous. Nous sommes contentes de notre avancement et de la réalisation de ce projet. Quant à notre méthode de travail, nous avons essayé de la repenser mais celle-ci nous convient parfaitement et nous avons donc décidé de ne pas la changer.