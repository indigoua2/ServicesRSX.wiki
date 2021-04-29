# Configuration

## Conventions et bonnes pratiques pour le repository

Présentation et explication de vos conventions.

## Workflow de développement

Explication + schéma de toutes les étapes depuis l'édition d'un fichier de configuration en local jusqu'au déploiement dans un container sur un VPS.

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
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<th>S15 10/05</th>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<th>S16 17/05</th>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
	</tr>
</table>

## Organisation du travail

Pour ce projet nous avons décidé de travailler majoritairement via des réunions Discord en plus des heures de TP. En effet, nous préférons configurer les services toutes ensemble afin que chacune ait une bonne compréhension de la matière. Cela nous permet également de partager notre savoir sur les différents points qui, pour certaines, peuvent être plus compliqués.
 
Concernant l'analyse des différents services, nous avons préférés réaliser ceci chacune individuellement car ce travail se réalise plus ou moins rapidement et la relecture des analyses des autres membres du groupe ont permis la finalisation rapide de cette étape.
 
Pour ce projet nous avons donc commencé par réaliser toutes les analyses afin de pouvoir ensuite se plonger dans la configuration du réseau, ce choix a aussi été motivé par le fait que nous n'avions plus accès aux VPS pendant quelques semaines. Cet incident à fait que nous avons du commencer la configuration en local pour ensuite la transposer sur nos VPS.
 
Nous réalisons au moins une réunion par semaine en plus des heures de TP afin de pouvoir avancer convenablement sur ce projet.

*Le responsable du prototype décrit, dans une section spécifique du wiki, la manière dont le groupe s’est organisé et analyse ce fonctionnement à plusieurs reprises au fil du projet, en proposant à chaque fois des modifications permettant d’augmenter l’efficacité du groupe.   Il indique si ces modifications ont été profitables ou pas après leur mise en place. *

### Bilan 1 au x/x/x
	Ce qui fonctionne dans notre méthode 
	Ce qui ne fonctionne pas dans notre méthode
	Nouvelles mesures mises en place
### Bilan 2 au x/x/x