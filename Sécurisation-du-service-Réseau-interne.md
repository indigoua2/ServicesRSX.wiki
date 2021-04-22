# Analyse de sécurité

## Identification des risques pour le service DNS INTERNE et ERP (WEB)

<details> 
<summary>DNS INTERNE</summary>

On retrouve plusieurs types d'attaques contre les serveurs DNS **INTERNE**  : 

Les attaques de type **'Man in the Middle'**. Dans ces types d'attaques, les pirates manipulent les entrées du cache d'un serveur DNS afin de les persuader de répondre aux demandes avec de fausses adresses de destination. 
 
Le **DNS ID spoofing** consiste à récupérer le numéro d’identification d’une requête DNS soit en écoutant le réseau ou en utilisant une faille sur le serveur permettant la prédiction de ce numéro. Avec ce numéro, l’usurpateur va répondre à la requête du client DNS en faussant la réponse. Cela causera le fait que le client utilisera l’IP du pirate.

  > Ursupation DNS **INTERNE** 

Le **déni de service** consiste à inonder le serveur de requêtes afin de le rendre inefficace. En d'autres mots, il surcharge le serveur l'empêchant de répondre aux requêtes et, de ce fait, les utilisateurs ne pourront l'utiliser. 
 
   > Une attaque DDoS réussie contre un serveur DNS peut provoquer une panne, ce qui rend les utilisateurs incapables de naviguer sur le Web (entre autres).

</details>

<details> 
<summary>WEB</summary>

On retrouve plusieurs types d'attaques contre les services WEB  : 

**L'injection SQL** est une vulnérabilité qui permet à l'attaquant d'envoyer ou d'"injecter" des instructions SQL de manière malveillante et malencontreuse dans le code SQL programmé pour la manipulation de la base de données, ce qui mettrait en danger toutes les données stockées. L'objectif de cette attaque est de pouvoir modifier le comportement de nos requêtes par le biais de paramètres indésirables, ce qui permet de falsifier des identités, d'obtenir et de divulguer des informations de la base de données.

**Cross-Site Scripting (XSS)**, il s'agit d'une vulnérabilité ou, plutôt, d'un ensemble de vulnérabilités, qui permettent, en utilisant les paramètres d'entrée de l'application, de modifier et d'ajouter du code à celle-ci.

> Ces vulnérabilités se trouvent sur le serveur, mais sont destinées à attaquer le client.

> En général, il est nécessaire que le client suive un lien dans l'application, dans lequel un paramètre a été modifié, pour permettre l'ajout de code, qui sera exécuté dans le navigateur du client.

Lors de la navigation sur des pages **HTTP**, toutes les informations échangées entre notre appareil et le serveur du site peuvent être interceptées. Cela signifie que lors de la saisie de noms d'utilisateur, de mots de passe ou du remplissage de formulaires, par exemple, toutes ces données peuvent être compromises.

Une page HTTP ne chiffre pas le contenu. Tout ce qui est envoyé est exposé à l'interception par des intrus disposant des connaissances nécessaires. Logiquement, cela affecte notre vie privée et notre sécurité.


L'attaque **DDOS**, ou Déni de services est également un attaque que l'on peut retrouver à l'encontre des sites web. Le but de cette attaque est de rendre indisponible un service web en le surchargeant, soit en saturant sa bande passante, soit en épuisant ses ressources en lançant un très grand nombre de sessions, de requêtes, de traitements … Le site pourrait également servir de serveur de rebond pour attaquer la véritable cible, le site sera alors également impacté. 
</details>

## Contre-mesures possibles pour sécuriser les services

<details> 
<summary>DNS INTERNE</summary>

Avant tout et pour éviter des grands risques, nous avons décidé de séparer la répartition des serveurs en deux zones. Une zone **INTERNE** contenant tous les services qui ne doivent être accessible que depuis "l'intérieur" et cela nous permet de paramétrer des restrictions/autorisations des requêtes. Ceci nous évitera d'avoir des requêtes de n'importe quel client venant de n'importe quel réseau. 

   > La différenciation du DNS Interne et Externe est indispensable !

La sécurisation de ce service passera aussi par l'utilisation de `DNSSec`, qui est une signature électronique qui authentifie la source des réponses.
   > Prévention du cache poisoning

Afin d'empêcher un pirate d'obtenir des informations sur notre version de Bind et en connaître les failles, il est nécessaire de masquer celle-ci.

Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones.

</details>

<details>
<summary>WEB</summary>

Tout d'abord et concernant le SQL INJECTION, il est indispensable de répérer et traiter ce genre d'attaque.
Voici une liste de solutions applicables :

Une première solution serait d'implémenter un pare-feu d'application Web (WAF). Ce dernier peut détecter et bloquer les attaques par injection SQL de base. 
On peut aussi mettre en place des systèmes de détection d'intrusion (IDS). Qu'ils soient basés sur le réseau ou sur l'hôte, ils peuvent être réglés pour détecter les attaques par injection SQL. Les IDS basés sur le réseau peuvent surveiller toutes les connexions au serveur de base de données et signaler toute activité suspecte. Un IDS basé sur l'hôte peut surveiller les journaux du serveur Web et alerter lorsque quelque chose d'étrange se produit. 

Dans le cas d'un attaque DDoS, utiliser la géolocalisation et le bloquage d'IP par exemple.Les adresses IP sont l'identifiant unique donné à chaque appareil sur Internet.

> Si une IP donnée visite votre site web des dizaines, des centaines ou des milliers de fois pendant une attaque active, il suffit de la bloquer. Il ne pourra alors plus faire de dégâts et sera simplement rejeté. De cette façon, vous pouvez régler une partie du problème vous-même.

**Attribution de droits minimums à l'utilisateur qui se connectera à la base de données.**

L'utilisateur que nous utilisons pour nous connecter à la base de données à partir de notre code doit avoir les bons privilèges pour effectuer les actions dont nous avons besoin. N'utilisez jamais un utilisateur root ayant accès à toutes les bases de données, car cela faciliterait l'accès des pirates à toutes les informations.

**Une connexion HTTP standard sur Internet** peut facilement être détournée. L'objectif d'une connexion HTTPS est d'empêcher cela : crypter les données pour garantir une transmission sécurisée des données. La transmission est cryptée et le serveur est authentifié.

Lorsqu'un utilisateur clique sur un lien ou confirme une entrée URL dans la barre d'adresse avec le bouton Enter, le navigateur établit une connexion. Le serveur présente un certificat qui l'authentifie comme un fournisseur authentique et de confiance. Une fois que le client a vérifié l'authenticité, il envoie une clé de session qui ne peut être lue que par le serveur. Sur la base de ces données clés, le cryptage peut maintenant être effectué. Normalement, un certificat SSL est utilisé.

</details>

## Justification et contre-mesures mises en place pour DNS INTERNE

<details> 
<summary>DNS INTERNE</summary>

D'abord, pour sécuriser notre DNS INTERNE, il est nécessaire d'utiliser la dernière version de BIND.

De plus et comme indiqué dans les [Contre-mesures possibles](#contre-mesures), il est nécessaire de mettre en place `DNSSec` nous permettant ainsi de pouvoir gérer la protection des données et des enregistrements DNS. Il sera donc indispensable d'activer `dnssec-validation` qui permet de signer les paquets afin d'éviter l'usurpation d'identité.

Nous avons mis en place l'autorisation des requêtes venant d'une liste de réseaux/sous-réseaux afin de n'accepter que les requêtes propres à la zone interne. Nous avons modifié le fichier **named.conf.options** en ajoutant: 
``` 
allow-query {
		127.0.0.1;
		172.16.0.0/24;
		192.168.1.0/24;
		192.168.2.0/24;
		192.168.3.0/24;
		192.168.4.0/24;
		192.168.5.0/24;
};
``` 
Nous avons également choisi de cacher la version de Bind afin d'empêcher les éventuels pirates à trouver les failles. Pour connaître la version de Bind, il faut utiliser la commande ```named -v```. Il suffira de modifier également le fichier **named.conf.options** avec la commande : 
```
version "Inconnu";
```
 
 
Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones. On modifie également le fichier **named.conf.options** :_
``` 
allow-transfer { none; };
```

</details>

<details> 
<summary>WEB</summary>

Pour le web, l'utilisation de HTTPS est indispensable.

L'utilisation de HTTPS ne nécessite pas l'installation de logiciels supplémentaires. Cela signifie qu'il peut être utilisé sans restriction par n'importe qui. L'authentification par un certificat inspire également confiance aux clients potentiels.

> Nous avons dû créer les certificats nous-mêmes.

Au niveau de la base de données, les accès donnés aux utilisateurs sont MINIMAUX, afin de protéger les données de ces derniers.
</details>
