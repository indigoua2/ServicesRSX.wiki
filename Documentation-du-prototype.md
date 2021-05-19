# Guide de maintenance
```Le guide de maintenance explique comment mettre à jour et configurer adéquatement un VPS vierge (ex : mises à jour des packages, installation de Docker, organisation des fichiers, gestion des utilisateurs, …)```


Les différents fichiers se retrouvent dans [[Services|https://github.com/indigoua2/ServicesRSX/tree/main/Services]]. Dans ce répertoire vous allez trouver 3 sous-répertoires, qui représentent les différentes zones ; ```DMZ```, ```INTERNE```, et ```USER```. Chaque zone contient d'autres répertoires, qui représentent les services déployés dans la zone en question, et chacun d'entre eux possède donc les différents fichiers de configuration nécessaires (la hiérarchie propre à chaque service peut être retrouvée la documentation du service en question) :

* DMZ
    * MAIL ([[détails|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-Mail]])
    * SOA-EXT ([[détails|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-DNS]])
    * VOIP ([[détails|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-VoIP]])
    * WEB ([[détails|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-Web]])
    * docker-compose.yml
* INTERNE ([[détails|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-R%C3%A9seau-interne]])
    * DB
    * ERP
    * RESOLVER
    * SOA-INTERNE
    * docker-compose.yml
* USER
    * Atelier
        * Dockerfile
        * atelier.yml
        * resolv.conf
    * Commerciaux _(même structure que pour l'atelier, l'unique différence est le nom du docker-compose)_
    * Compta _(même structure que pour l'atelier, l'unique différence est le nom du docker-compose)_
    * Direction _(même structure que pour l'atelier, l'unique différence est le nom du docker-compose)_
    * Secretariat _(même structure que pour l'atelier, l'unique différence est le nom du docker-compose)_



## Configuration générale à respecter

Concernant les différents USER, chaque dossier suit la même hierarchie. Chaque d'entre eux possède un ```Dockerfile```, qui va permettre d'installer les logiciels adéquats pour utiliser les différents service, un ```docker-compose.yml``` (qui possède un nom de fichier différent selon le USER), utilisé pour créer le container du USER et lui attribuer une IP précise dans le sous-réseau adéquat, et un ```resolv.conf``` qui permet au container de connaitre le résolveur auquel il doit s'adresser pour effectuer ses requêtes. <br>
Pour plus de clarté, nous allons prendre l'Atelier comme exemple ; <br><br>

Le ```Dockerfile``` contient les lignes suivantes :
```shell
FROM ubuntu:latest

RUN apt-get update -y
RUN apt-get install -y vim nano
RUN apt-get install -y dnsutils net-tools iputils-ping 
RUN apt-get install -y curl elinks
RUN apt-get install iputils-ping

RUN useradd -ms /bin/bash  atelier
USER atelier

COPY resolv.conf /etc/resolv.conf
# Permet de maintenir le conteneur en vie
CMD tail -f /dev/null
```
<br>

Le fichier ```atelier.yml``` (représentant donc le docker-compose) comporte les lignes suivantes :
```yml
version: "2"

services:

  atelier:
    build: .
    networks:
      atelier_net:
          ipv4_address: 192.168.1.1
    volumes:
      - ./resolv.conf:/etc/resolv.conf
    container_name: atelier

networks:

  atelier_net:
      ipam:
          driver: default
          config:
              - subnet: 192.168.1.0/24
                gateway:  192.168.1.254
```
<br>

Et le fichier ```resolv.conf``` est composé d'une ligne unique : 
```conf
nameserver 172.16.0.1
```

## Mettre à jour et configurer un VPS vierge

1. Installer docker. (c)

<details>
<summary>&emsp; Commandes</summary>

```shell
sudo apt-get remove docker docker-engine docker.io containerd runc
```

```shell
sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release
```

```shell
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

```shell
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

```shell
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

</details>

2. Installer docker-compose. (d)

<details>
<summary>&emsp; Commandes</summary>

```shell
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

```shell
sudo chmod +x /usr/local/bin/docker-compose
```

</details>

## Ajout - suppression - modification

### Ajouter un USER

Pour ajouter un utilisateur, il est uniquement nécessaire d'aller modifier le docker-compose du département dans lequel on souhaite ajouter quelqu'un, et y ajouter les lignes suivantes, dans la section services (toujours en nous basant sur l'atelier) : 

```yml
NOM_SERVICE:
    build: .
    networks:
      NOM_POOL:
          ipv4_address: ADRESSE_IP
    volumes:
      - ./resolv.conf:/etc/resolv.conf
    container_name: NOM_CONTAINER
```
**NOM_SERVICE** représente le nom du service à démarrer. Le contenu de chaque service permet de décrire à Docker comment démarrer le conteneur pour ce service. <br>
**NOM_POOL** représente le nom du sous-réseau auquel appartient l'adresse. Dans l'exemple [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-prototype/_edit#configuration-g%C3%A9n%C3%A9rale-%C3%A0-respecter]], ce serait ```atelier_net```. <br>
**ADRESSE_IP** doit faire partie du pool d'adresses précisé dans la section plus bas ; ```networks```. <br>
**NOM_CONTAINER** est le nom du container qui sera créé et possèdera donc l'adresse IP précisée au dessus.


### Containers - images 

1. Démarrer un container
```shell
docker start NOM_CONTAINER
```

2. Arrêter un container
```shell
docker stop NOM_CONTAINER
```

3. Supprimer un container
```shell
docker rm NOM_CONTAINER
```

4. Supprimer une image 
```shell
docker rmi NOM_IMAGE
```



# Guide de déploiement
```Le guide de déploiement explique clairement comment déployer chaque service sur un VPS vierge (idéalement : une commande docker run ou docker-compose up). + La procédure de déploiement est simple et fonctionnelle (démo)```

Etant donné que nous possédons des docker-compose pour tous les éléments mis en place, le déploiement de chaque service se fait en quelques commandes ;

1. Nous commençons par exécuter le docker-compose depuis le dossier adéquat(liens vers les différents docker-compose : [[DMZ|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/docker-compose.yml]], [[INTERNE|https://github.com/indigoua2/ServicesRSX/blob/main/Services/INTERNE/docker-compose.yml]], [[Ateliers|https://github.com/indigoua2/ServicesRSX/blob/main/Services/USER/Atelier/atelier.yml]], [[Commerciaux|https://github.com/indigoua2/ServicesRSX/blob/main/Services/USER/Commerciaux/commerciaux.yml]], [[Compta|https://github.com/indigoua2/ServicesRSX/blob/main/Services/USER/Compta/compta.yml]], [[Direction|https://github.com/indigoua2/ServicesRSX/blob/main/Services/USER/Direction/direction.yml]], [[Secrétariat|https://github.com/indigoua2/ServicesRSX/blob/main/Services/USER/Secretariat/secretariat.yml]]).
```shell
docker-compose up -d 
```

2. Une fois que le container est créé, il est possible de se rendre à l'intérieur de celui-ci ;
```shell
docker exec -ti nom_container /bin/bash
````


## Troubleshoot

1. Une fois exécuté, il est possible de voir les containers qui sont créés, ainsi que leur état, suite à l'exécution du docker-compose ;
```shell
docker ps -a
````

2. Il est également possible de voir les différentes images utilisées ;
```shell
docker images
````



# Sources 
* (c) https://docs.docker.com/engine/install/debian/
* (d) https://docs.docker.com/compose/install/

