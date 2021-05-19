## UpTimeRobot
Pour le monitoring de nos services, nous avons décidé d'utiliser UpTimeRobot.
 
![](https://github.com/indigoua2/ServicesRSX/blob/main/img/uptimerobot.png)
 
Ce logiciel effectue des vérifications périodiques à des intervalles déterminés que vous pouvez configurer vous-même dans le tableau de bord proposé par l'outil. Actuellement, cet intervalle peut être défini entre 5 minutes et 24 heures.
 
En cas de panne, UptimeRobot envoie des notifications aux comptes que vous avez saisis lors de sa mise en place. De cette façon, vous pouvez savoir immédiatement si un site est en panne et quand il sera de nouveau opérationnel.
En plus de notifier chaque fois que l'hébergement est en panne, il génère également des statistiques intéressantes qui peuvent être utiles pour décider de rester avec un hébergement ou de tout migrer vers un autre.

Parmi les fonctionnalités supplémentaires d'UptimeRobot, on trouve la possibilité de vérifier les sites qui nécessitent une authentification. Cette fonction est disponible dans la version gratuite.

## Alternatives[*](https://www.tutoriels-video.fr/surveiller-letat-de-votre-serveur-avec-monit-webmin-munin-logwatc/)
### LogWatch

Logwatch est un système configurable d'analyse de logs. Ce logiciel est très pratique puisqu’il vous envoie un résumé des différents fichiers de log par email tous les jours. En un coup d’oeil on peut voir si notre site subit des tentatives de piratage ou si un service bug.[*](https://doc.ubuntu-fr.org/logwatch)

### Munin

Munin est un outil pratique que l’on retrouve sur certains hébergeurs pour voir l’état de son serveur ou du réseau. Ça permet d’avoir une représentation graphique de la charge du serveur, de l’état de certains services, etc… Munin examine tous vos ordinateurs et se souvient de ce qu'il a vu. Il présente toutes les informations sous forme de graphiques via une interface Web.[*](https://munin-monitoring.org/)

### Cacti

Cacti est une interface complète pour RRDTool (Round-Robin database), il stocke toutes les informations nécessaires pour créer des graphiques et les remplir avec des données dans une base de données MySQL. Cacti est une solution complète pour la surveillance du réseau à travers des graphiques et la collecte de données, le tout grâce à la puissance de RRDTool. Nous pourrons disposer d'informations pratiquement en temps réel sur nos routeurs, commutateurs ou serveurs, sur le trafic des interfaces, les charges, les cpu, les températures, ...[*](https://www.cacti.net/what_is_cacti.php)
 
Ce système de surveillance contient un excellent collecteur de données, un système avancé de création de modèles et de graphiques et une interface complète de gestion des utilisateurs. Son installation n'est pas vraiment complexe, ce qui en fait l'un des systèmes open source les plus complets du moment.[*](https://fr.wikipedia.org/wiki/Cacti)


