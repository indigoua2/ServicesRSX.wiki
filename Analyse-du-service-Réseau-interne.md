# Analyse du service

## Cahier des charges

“Au niveau des employés, il est intéressant que vous proposiez un plan d’adressage IP, mais il ne vous est pas demandé de gérer la configuration IP des postes fixes et du réseau Wifi. Vous pourrez utiliser des IPs fixes pour implémenter l’adressage. Il faut cependant vous assurer que les postes puissent bénéficier d’un accès aux services internes et externes (résolution DNS, services web). Il vous est demandé de ne pas vous reposer sur les services de résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs. Un contrôle du trafic Web généré par les employés est souhaitable. Il peut en outre être intéressant de réfléchir à la gestion des identités des employés pour l’utilisation des services internes.“

## Eléments techniques

* Mise en place d'un serveur SOA interne
* Mise en place d'un serveur résolveur
* Plan d’adressage IP
* Mettre en place un contrôle de trafic web généré par les employés
* Gestion des identités des employés au niveau des services internes
* Mise en place d'un serveur web ERP gérant l'intranet

## Solutions possibles

### SOA interne et Résolveur

Le SOA interne est le responsable de toutes les informations concernant cette zone, le résolveur est le serveur qui se charge de répondre aux requêtes récursives des clients. 
 
Dans la zone interne, nous allons mettre en place 2 serveurs : un pour le SOA et un pour le résolveur. La création d’un résolveur DNS privé procure au moins trois avantages : la protection de la vie privée, l’assurance que les informations obtenues sont vraies, et la rapidité.[*](https://www.deltasight.fr/resolveur-dns-prive-grace-a-bind9/)

<details>
<summary>Bind9</summary>
Le serveur DNS Bind a la particularité d’être à peu près aussi vieux qu’Internet, c’est assez logiquement la référence du secteur.[*](https://www.deltasight.fr/resolveur-dns-prive-grace-a-bind9/)
 
Bind9 est un logiciel libre transparent, sous licence MPL 2.0 (= Mozilla Public License ; licence libre ([[1|https://fr.wikipedia.org/wiki/Mozilla_Public_License]])). Les utilisateurs sont libres de lui ajouter des fonctionnalités et de contribuer à la communauté via [[Gitlab|https://gitlab.isc.org/isc-projects/bind9/-/blob/main/CONTRIBUTING.md]] ([[2|https://www.isc.org/bind/]]). Bind9 est le serveur de référence qui s’appuie directement sur les RFC (= ensemble de documents qui font référence auprès de la Communauté Internet et qui décrivent et aident à l'implémentation, débattent de la majorité des normes, standards, technologies et protocoles liés à Internet et aux réseaux en général. ([[3|https://www.commentcamarche.net/contents/533-les-rfc]])) pour implémenter le protocole DNS ([[4|https://www.deltasight.fr/resolveur-dns-prive-grace-a-bind9/]]). 
 
Les serveurs BIND9 peuvent être récursifs, c’est-à-dire interroger tour à tour les serveurs DNS nécessaires jusqu'à obtenir la réponse, et la transmettre à leur client.[*](https://doc.ubuntu-fr.org/bind9)
 
En tant que serveur autoritaire, BIND9 lit les données d'une zone dans un fichier sur son serveur hôte et il fait autorité pour cette zone.[*](https://guide.ubuntu-fr.org/server/dns-configuration.html)
</details>

<details>
<summary>Unbound</summary>
Le deuxième résolveur DNS le plus utilisé est sans doute Unbound.[*](https://www.bortzmeyer.org/unbound.html) 

Unbound est un résolveur DNS de validation, récursif et de mise en cache.
L'implémentation C de Unbound est développée et maintenue par NLnet Labs. Elle est basée sur des idées et des algorithmes tirés d'un prototype Java développé par Verisign Labs, Nominet, Kirei et ep.net.

Unbound est conçu comme un ensemble de composants modulaires, de sorte que la validation DNSSEC (DNS sécurisé) et les stub-resolvers (qui ne fonctionnent pas comme un serveur, mais sont liés à une application) sont facilement réalisables. ([[5|https://alternativeto.net/software/unbound/about/]])

NLnet Labs a également développé NSD (Name Server Deamon) qui est un serveur autoritaire. Il a été développé pour des opérations dans des environnements où la vitesse, la fiabilité, la stabilité et la sécurité sont d'une grande importance.[*](https://nlnetlabs.nl/projects/nsd/about/)
</details>

<details>
<summary>PowerDNS</summary>
PowerDNS est un serveur DNS qui fonctionne sur la plupart des dérivés d'Unix. PowerDNS propose un grand nombre de backends différents, allant de simples fichiers de zone de style BIND à des bases de données relationnelles et des algorithmes d'équilibrage de charge/de basculement. Un récurseur DNS est également inclus dans un programme séparé.
PowerDNS fournit un DNS faisant autorité, une résolution DNS, une préparation à l'intégration en entreprise, une API pour fournir des zones et des enregistrements et un devTools de débogage.
 
PowerDNS fournit des données DNS stockées dans des fichiers texte ou dans des bases de données tierces telles que MySQL, PostgreSQL, Microsoft SQL Server, Oracle ou Sybase. ([[6|https://alternativeto.net/software/powerdns/about/]])

PowerDNS Authoritative Server est un serveur de noms polyvalent qui prend en charge un grand nombre de backends (fichiers de zone simples ou dynamiques, se sont des banques de données contenant les enregistrements DNS).[*](https://doc.powerdns.com/authoritative/#)

PowerDNS Recursor est un serveur de haute performance qui alimente la résolution DNS d'au moins 100 millions d'abonnés, il possède également des mesures anti-usurpations avancées.[*](https://www.powerdns.com/recursor.html)
</details>

<details>
<summary>Dnsmasq</summary>
Dnsmasq (pour DNS masquerade ([[7|https://en.wikipedia.org/wiki/Dnsmasq]])) est un transitaire DNS et un serveur DHCP léger et facile à configurer. Il est conçu pour fournir un DNS et, en option, un DHCP, à un petit réseau. Il peut servir les noms des machines locales qui ne sont pas dans le DNS global. Le serveur DHCP s'intègre au serveur DNS et permet aux machines avec des adresses allouées par DHCP d'apparaître dans le DNS avec des noms configurés soit dans chaque hôte, soit dans un fichier de configuration central.([[8|https://alternativeto.net/software/dnsmasq/about/]]) Dnsmasq prend en charge les normes Internet modernes telles que IPv6 et DNSSEC, l'amorçage du réseau avec prise en charge de BOOTP, PXE et TFTP. ([[7|https://en.wikipedia.org/wiki/Dnsmasq]])
</details>

#### Comparatif

<table>
	<tr>
		<th>Bind9</th>
		<th>Unbound</th>
		<th>PowerDNS</th>
		<th>Dnsmasq</th>
	</tr>
	<tr>
		<td>+ Utilisé par 70% des serveurs DNS - réputé</td>
		<td>+ Très sécurisé</td>
		<td>+ Très sécurisé</td>
		<td>+ Facile à configurer</td>
	</tr>
	<tr>
		<td>+ Documentation très complète</td>
		<td>+ Très rapide</td>
		<td>+ Grand nombre de backend différents</td>
		<td>+ Fourni aussi du DHCP et du TFTP</td>
	</tr>
	<tr>
		<td>+ Couvre toutes les fonctionnalités DNS de base</td>
		<td>+ Supporte sur FreeBSD, OpenBSD, NetBSD, Linux et Windows</td>
		<td>+ Facile à configurer</td>
		<td>+ Met en cache toutes les requêtes DNS, donc plus rapide</td>
	</tr>
	<tr>
		<td>+ Supporte Linux, NetBSD, FreeBSD, OpenBSD, macOs et Windows</td>
		<td>- Peu de documentation</td>
		<td>+ Fonctionne sur la plupart des dérivés d'Unix</td>
		<td>+ Fait pour les petites réseaux</td>
	</tr>
	<tr>
		<td>+ Supporte DNSSEC</td>
		<td></td>
		<td>+ Pour les petites installations</td>
		<td>- Documentation moyenne</td>
	</tr>
	<tr>
		<td>- Lourd en terme de code donc plus lent</td>
		<td></td>
		<td>+- Documentation correcte</td>
		<td></td>
	</tr>
	<tr>
		<td>- Compliqué à configurer</td>
		<td></td>
		<td></td>
		<td></td>
	</tr>
</table>
Sources utilisées : ([[6|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-DNS]])([[7|https://en.wikipedia.org/wiki/Dnsmasq]])([[8|https://alternativeto.net/software/dnsmasq/about/]])([[9|https://dnswatch.com/dns-docs/UNBOUND/]])([[10|https://doc.powerdns.com/authoritative/security.html]])([[11|https://doc.powerdns.com/]])([[12|https://ns1.com/resources/bind-dns-pros-cons-and-alternatives]])([[13|https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software]])([[14|https://alanporter.com/blog/2014-03-09/dnsmasq-unbound]])([[15|https://thekelleys.org.uk/dnsmasq/doc.html]])

### Intranet - ERP web

Pour l'intranet, on retrouve plusieurs solutions, celles-ci sont disponibles [ici](https://github.com/clementinesacre/AdminReseauxII/wiki/Analyse-du-service-Web). Dans la zone interne, on retrouve une base de donnée et un serveur web procurant un site dynamique. Ce site doit avoir accès aux données de la DB tout en contrôlant cet accès.

## Solution choisie + détails
### SOA et résolveur
Nous avons décidé d’implémenter **Bind9** au niveau de nos différents DNS. 
BIND (Berkeley Internet Name Domain) est le serveur DNS le plus utilisé de nos jours. Il est totalement open-source et fournit beaucoup de fonctionnalités (IPv6, DNSSEC, …). De plus, Bind offre de nombreux outils permettant la gestion d’un name serveur (nslookup, dig, host, …). Les avantages de Bind sont nombreux, par exemple, le fait qu’il soit populaire signifie qu’il a une large communauté et donc une bonne documentation. De plus, Bind est reconnu comme étant un serveur stable, il est l'un des seuls serveurs DNS qui couvre toutes les fonctionnalités DNS de base. Bind peut également être implémenté sur différents systèmes d’exploitation (Linux, Windows, macOS, …). ([[17|https://ns1.com/resources/bind-dns-pros-cons-and-alternatives]])

### ERP web 

Pour l'intranet, celui-ci va être implémenté par Apache (plus d'informations voir : [Service Web](https://github.com/clementinesacre/AdminReseauxII/wiki/Analyse-du-service-Web))

## Etapes de configuration

- [ ] Installer Bind9

- [ ] Implémenter Bind en tant que SOA interne (avec les différents fichiers de configurations et de zones)
   - [ ] Modifier le fichier named.conf.options en précisant les instructions adéquates
   - [ ] Créer le fichier de zone l2-1.ephec-ti.be dans le répertoire master et y mettre les instructions adéquates
   - [ ] Créer le fichier reverse 0.16.172.in-addr.arpa dans le répertoire master et y mettre les instructions adéquates
   - [ ] Préciser les deux fichiers de zone créés dans le named.conf.default-zones

- [ ] Implémenter Bind en tant que résolveur
   - [ ] Création de la zone de recherche directe fresh.local, copier le modèle de zone db.local en le renommant en db.fresh.local
   - [ ] Création de la zone de recherche inversée fresh.local
   - [ ] Paramétrage de named.conf.local avec les zones

<h6>Toutes les sources peuvent être retrouvées [[ici|https://github.com/clementinesacre/AdminReseauxII/wiki/Sources-analyses-R%C3%A9seau-interne]].</h6>