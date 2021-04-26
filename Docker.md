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

```shell
FROM ubuntu:latest

RUN apt-get update && apt-get install -y bind9
RUN apt-get install -y dnsutils net-tools iputils-ping 

WORKDIR /etc/bind
COPY named.conf /etc/bind/named.conf

EXPOSE 53/udp 53/tcp
```

## Explication d'un docker-compose
Coming soon

## Différentes commandes possibles[*](https://www.digitalocean.com/community/tutorials/docker-explicado-como-crear-contenedores-de-docker-corriendo-en-memcached-es)
Le Docker container nous montre la liste des commandes qui peuvent être exécutées. Pour pouvoir l'exécuter, ce que vous devez entrer est ```docker container + COMMANDE```.

> Par exemple, les logs. Si vous voulez voir les logs, il vous suffit d'exécuter docker container logs.

`docker pull NomImage` . Cette commande nous permet de télécharger une image prête à l'emploi et fonctionnelle.

`docker restart` permet de redémarrer un container qui était déjà en cours d'exécution.

`docker ps -a` nous montre quels containers sont créer et nous permet de voir le statut du container. Cela ne veut pas dire qu’ils sont tous UP (en cours d'exécution) puisqu’il se peut que certains soient EXITED.

`docker rm NomContainer`, il nous permet d’éliminer un ou plusieurs container (pour voir les containers créés, il suffit d’écrire `docker ps -a` et puis de choisir le docker à éliminer)

Pour voir les images créées, il faut exécuter `docker images`
`docker rmi NomImage` nous permet de supprimer une image déjà créée.



