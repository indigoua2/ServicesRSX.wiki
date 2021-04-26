## Introduction à Docker 
L'idée derrière Docker est de créer des conteneurs légers et portables pour les applications logicielles qui peuvent fonctionner sur n'importe quelle machine sur laquelle Docker est installé, quel que soit le système d'exploitation utilisé, ce qui facilite également les déploiements.[*](https://www.javiergarzas.com/2015/07/que-es-docker-sencillo.html)

## Explication d'un Dockerfile[*](https://docs.docker.com/engine/reference/builder/)
Un Dockerfile est un document contenant des instructions pouvant être utilisées en ligne de commande afin de créer une image Docker. Chaque commande du Dockerfile correspond à une “layer” permettant la construction de l’image Docker. Nous retrouvons différentes instructions telles que : USER, COPY, EXPOSE, FROM, CMD, WORKDIR, … [*](https://openclassrooms.com/fr/courses/2035766-optimisez-votre-deploiement-en-creant-des-conteneurs-avec-docker/6211517-creez-votre-premier-dockerfile)

* Un Dockerfile doit absolument commencer par l’instruction ```FROM``` qui n’est utilisable qu’une fois, cette instruction permet de définir l’image parent que nous allons utiliser (debian, ubuntu, …). 
* La commande ```RUN``` qui permet l’exécution d’une commande dans le container au-dessus de l’image actuelle. 
* ```COPY``` permet la copie/téléchargement de fichiers, répertoires ou URL de fichiers distants <src> et de les ajouter à l’image au chemin <dest>. 
* Avec ```WORKDIR``` on peut changer le répertoire courant, cela correspond au ```cd``` en ligne de commande.
* ```EXPOSE``` est utilisé pour indiquer le/les port(s) sur lequel l’application écoute.
* ```USER``` cette commande définit le nom de l’utilisateur/groupe d’utilisateur à utiliser pour toutes les instructions exécutées dans le Dockerfile.
* La dernière commande d’un Dockerfile qui doit également toujours être présente c’est l’instruction ```CMD``` qui indique au container docker quelle commande exécuter lors de son démarrage.
 
Pour indiquer un commentaire dans un Dockerfile, vous devez utiliser **#** en début de ligne. Ces lignes seront ignorées au moment de l’exécution des commandes du Dockerfile.

```dockerfile
FROM ubuntu:latest

RUN apt-get update && apt-get install -y bind9
RUN apt-get install -y dnsutils net-tools iputils-ping 

WORKDIR /etc/bind
COPY named.conf /etc/bind/named.conf

EXPOSE 53/udp 53/tcp
```

## Explication d'un docker-compose


Docker Compose est un outil qui permet de décrire et gérer (en ligne de commande) plusieurs conteneurs comme un ensemble de services inter-connectés. Le fichier dans le quel sont écrit les instructions est de type YAML (.yml).
Pour mieux illustrer mes explications, j'ai décidé de prendre une partie du docker-compose consacrée au DNS public.

* La première ligne que nous retrouvons dans un docker-compose est l'instruction `version`, qui représente la version de la syntaxe du fichier docker-compose.
```yml
version: "2"
```

* Ensuite nous définissons l’ensemble des services à exécuter grâce à la commande `services`. Pour chaque service, la structure est identique. Nous commençons par déclarer le `nom du service` (_soa-ext_) à démarrer. Le contenu de chaque service décrit comment Docker doit démarrer les conteneurs pour ces services.
    * La première ligne du service consiste à préciser, via l'instruction `build`, le dossier sur lequel le container et l’image vont se baser pour se construire. 
    * La commande `ports` permet de définir les différents ports qui seront exposés sur le container.
    * La commande `network` permet de définir les différentes informations concernant le réseau du service.
        * En dessous de network, le `nom du sous-réseau` auquel le service appartient est précisé (_dmz_). Ce nom de sous-réseau devra être défini par la suite (voir ci-dessous).
            * et en dessous de celui-ci, l’adresse du container est précisée via la commande `ipv4_address`.
    * Ensuite, les volumes du service sont définis grâce à la commande `volumes`. Les volumes vont permettre de sauvegarder et faire persister les données et de les partager entre les conteneurs. Les volumes sont donc des répertoires ou des fichiers qui se trouvent en dehors de Docker et qui existent comme des répertoires et des fichiers normaux sur le système de fichiers hôte. Si un changement est fait dans un des fichiers précisé dans les volumes, il suffit simplement de relancer le container ; il n'est pas nécessaire de tout effacer (les containers et les images) et tout redémarrer.
    * Après ça, le nom du container est précisé avec la commande `container_name`.
    * Et enfin, il est également possible, via l'instruction `command`, de préciser des commandes qui doivent être lancées lors du démarrage du service. 
```yml
services:
  soa-ext:
    build: ./SOA-EXT/.
    ports:
      - "53:53/udp"
      - "53:53/tcp"
    networks:
      dmz:
          ipv4_address: 172.16.1.2
    volumes:
      - ./SOA-EXT/named.conf:/etc/bind/named.conf
      - ./SOA-EXT/named.conf.local:/etc/bind/named.conf.local
      - ./SOA-EXT/l2-1.ephec-ti.be:/etc/bind/l2-1.ephec-ti.be
    container_name: soa-ext
    command: "named -c /etc/bind/named.conf -g"
```

* Après la déclaration des différents services, il est ensuite nécessaire de définir les différents réseaux existants, et ce via la commande `networks`.
    * Pour définir un réseau, on commence par lui donner un `nom` (_dmz_). Ce nom est donc l'étiquette de la section des réseaux, afin qu'elle soit par la suite accessible dans la section des services. 
    * Ensuite, nous écrivons la commande `ipam`, qui permet de. 
IPAM est le nom de la section de configuration.
IPAM est un acronyme qui signifie "IP Address Management".
Nous pouvons également voir que l'IPAM configuré est utilisé pour configurer le réseau et que tous les conteneurs de ce réseau auront une adresse IP dans ce sous-réseau.
    * Dans celle-ci, nous précisons la commande `driver` qui permet de. Dans cet exemple, le pilote de réseau utilisé dans la mise à disposition est "overlay", qui fournit une connectivité réseau multi-hôtes et l'équipe informatique du réseau peut utiliser les paramètres IPAM préférés pour ce réseau.
    * Ensuite, la commande `config` va permettre de.
    * Et pour finir, On définit donc le `subnet`, et ensuite sa `gateway`.
```yml
networks:

  dmz:
      ipam:
          driver: default
          config:
              - subnet: 172.16.1.0/24
                gateway: 172.16.1.254
```

([[1|https://web.leikir.io/docker-compose-un-outil-desormais-indispensable/]])
([[2|https://riptutorial.com/docker-compose]])
([[3|https://blog.container-solutions.com/understanding-volumes-docker]])
([[4|https://www.docker.com/blog/docker-networking-design-philosophy/]])


## Différentes commandes possibles[*](https://www.digitalocean.com/community/tutorials/docker-explicado-como-crear-contenedores-de-docker-corriendo-en-memcached-es)
Le Docker container nous montre la liste des commandes qui peuvent être exécutées. Pour pouvoir l'exécuter, ce que vous devez entrer est ```docker container + COMMANDE```.

> Par exemple, les logs. Si vous voulez voir les logs, il vous suffit d'exécuter docker container logs.

`docker pull NomImage` . Cette commande nous permet de télécharger une image prête à l'emploi et fonctionnelle.

`docker restart` permet de redémarrer un container qui était déjà en cours d'exécution.

`docker ps -a` nous montre quels containers sont créer et nous permet de voir le statut du container. Cela ne veut pas dire qu’ils sont tous UP (en cours d'exécution) puisqu’il se peut que certains soient EXITED.

`docker rm NomContainer`, il nous permet d’éliminer un ou plusieurs container (pour voir les containers créés, il suffit d’écrire `docker ps -a` et puis de choisir le docker à éliminer)

Pour voir les images créées, il faut exécuter `docker images`
`docker rmi NomImage` nous permet de supprimer une image déjà créée.



