# Guide de maintenance

Les différents fichiers se retrouvent dans [[Services|https://github.com/indigoua2/ServicesRSX/tree/main/Services]]. Dans ce répertoire vous allez trouver 3 sous-répertoires, qui représentent les différentes zones ; ```DMZ```, ```INTERNE```, et ```USER```. Chaque zone contient d'autres répertoires, qui représentent les services déployés dans la zone en question, et chacun d'entre eux possède donc les différents fichiers de configuration nécessaires (la hiérarchie propre à chaque service peut être retrouvée dans la documentation du service en question) :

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
* USER ([[détails|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-prototype#configuration-g%C3%A9n%C3%A9rale-%C3%A0-respecter]])
    * Atelier
        * Dockerfile
        * atelier.yml
        * resolv.conf
    * Commerciaux _(même structure que pour l'atelier, sauf le nom du docker-compose ; commerciaux.yml)_
    * Compta _(même structure que pour l'atelier, sauf le nom du docker-compose ; compta.yml)_
    * Direction _(même structure que pour l'atelier, sauf le nom du docker-compose ; direction.yml)_
    * Secretariat _(même structure que pour l'atelier, sauf le nom du docker-compose ; secretariat.yml)_


## Configuration générale à respecter

Concernant les différents USERS, chaque dossier suit la même hiérarchie. Chacun d'entre eux possède un fichier ```Dockerfile```, qui va permettre d'installer les logiciels adéquats pour pouvoir utiliser/tester les différents services, un fichier ```docker-compose.yml``` (qui possède un nom de fichier différent selon le département), utilisé pour créer le container du USER et lui attribuer une IP précise dans le sous-réseau adéquat, et un fichier ```resolv.conf```, qui permet au container de connaitre le résolveur auquel il doit s'adresser pour effectuer des requêtes. <br>
Pour mieux comprendre, nous allons prendre l'**Atelier** comme exemple ; <br><br>

Le ```Dockerfile``` contient les lignes suivantes :

<details>
<summary>Voir plus</summary><br>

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

</details>

Le fichier ```atelier.yml``` (représentant donc le docker-compose) comporte les lignes suivantes :

<details>
<summary>Voir plus</summary><br>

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
</details>

Et le fichier ```resolv.conf``` est composé d'une ligne unique :

<details>
<summary>Voir plus</summary><br>
 
```conf
nameserver 172.16.0.1
```
</details><br>

--> Pour plus de détails concernant l'utilisation et le fonctionnement de docker, je vous renvoie vers cette [[page-ci|https://github.com/indigoua2/ServicesRSX/wiki/Docker]].

## Installations nécessaires

1. Installer docker. ([[1|https://docs.docker.com/engine/install/debian/]])

<details>
<summary>&emsp; Commandes</summary><br>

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

2. Installer docker-compose. ([[2|https://docs.docker.com/compose/install/]])

<details>
<summary>&emsp; Commandes</summary><br>

```shell
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

```shell
sudo chmod +x /usr/local/bin/docker-compose
```

</details>

## Ajout - suppression - modification

### Users

Pour ajouter un utilisateur, il est uniquement nécessaire d'aller modifier le docker-compose du département dans lequel on souhaite ajouter quelqu'un, et y ajouter les lignes suivantes, dans la section ```services``` (toujours en nous basant sur l'exemple de l'**Atelier**) : 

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
**NOM_CONTAINER** est le nom du container qui sera créé et possèdera donc l'adresse IP précisée juste au dessus.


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

Etant donné que nous possédons des docker-compose pour tous les éléments mis en place, le déploiement de chaque service se fait très facilement ;

1. Nous commençons par exécuter le docker-compose depuis le dossier adéquat.

**1a**. Pour les docker-compose de la [[DMZ|https://github.com/indigoua2/ServicesRSX/blob/main/Services/DMZ/docker-compose.yml]] et de l' [[INTERNE|https://github.com/indigoua2/ServicesRSX/blob/main/Services/INTERNE/docker-compose.yml]], la commande est la suivante : 
```shell
docker-compose up -d 
```
(le -d permet d'exécuter les conteneurs en arrière-plan)

**1b**. Tandis que pour les docker-compose de l' [[Atelier|https://github.com/indigoua2/ServicesRSX/blob/main/Services/USER/Atelier/atelier.yml]], des [[Commerciaux|https://github.com/indigoua2/ServicesRSX/blob/main/Services/USER/Commerciaux/commerciaux.yml]], de la [[Compta|https://github.com/indigoua2/ServicesRSX/blob/main/Services/USER/Compta/compta.yml]], de la [[Direction|https://github.com/indigoua2/ServicesRSX/blob/main/Services/USER/Direction/direction.yml]], du [[Secrétariat|https://github.com/indigoua2/ServicesRSX/blob/main/Services/USER/Secretariat/secretariat.yml]], la commande est la suivante : 
```shell
docker-compose -f NOM_DOCKERCOMPOSE.yml up  -d 
```

Ces commandes vont donc démarrer tous les containers qui se trouvent dans le docker-compose en question. <br><br>

Si nous souhaitons démarrer le service : 
* Soa externe --> il faut exécuter la commande **1a** depuis le dossier [[DMZ|https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ]].
* Web --> il faut exécuter la commande **1a** depuis le dossier [[DMZ|https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ]].
* Réseau interne --> il faut exécuter la **1a** commande depuis le dossier [[INTERNE|https://github.com/indigoua2/ServicesRSX/tree/main/Services/INTERNE]].
* Mail --> il faut exécuter la commande **1a** depuis le dossier [[DMZ|https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ]].
* VoIP --> il faut exécuter la commande **1a** depuis le dossier [[DMZ|https://github.com/indigoua2/ServicesRSX/tree/main/Services/DMZ]].
* Atelier --> il faut exécuter la commande **1b** depuis le dossier [[Atelier|https://github.com/indigoua2/ServicesRSX/tree/main/Services/USER/Atelier]].
* Commerciaux --> il faut exécuter la commande **1b** depuis le dossier [[Commerciaux|https://github.com/indigoua2/ServicesRSX/tree/main/Services/USER/Commerciaux]].
* Compta --> il faut exécuter la commande **1b** depuis le dossier [[Compta|https://github.com/indigoua2/ServicesRSX/tree/main/Services/USER/Compta]].
* Direction --> il faut exécuter la commande **1b** depuis le dossier [[Direction|https://github.com/indigoua2/ServicesRSX/tree/main/Services/USER/Direction]].
* Secrétariat --> il faut exécuter la commande **1b** depuis le dossier [[Secretariat|https://github.com/indigoua2/ServicesRSX/tree/main/Services/USER/Secretariat]].
<br>

2. Une fois que le container est créé, il est possible de se rendre à l'intérieur de celui-ci ;
```shell
docker exec -ti NOM_CONTAINER /bin/bash
````

## Démo
Pour la démonstration, je me baserai encore sur l'exemple de l'```Atelier``` ;

![](https://github.com/indigoua2/ServicesRSX/blob/main/img/DemoPrototype.gif)

## Troubleshooting

1. Une fois exécuté, il est possible de voir les containers qui sont créés, ainsi que leur état, suite à l'exécution du docker-compose ;
```shell
docker ps -a
````

2. Il est également possible de voir les différentes images existantes ;
```shell
docker images
````


## Erreurs fréquentes
Plusieurs erreurs peuvent apparaitre lors de la création / du lancement des différents services / utilisateurs. Voici une liste non-exhaustive :

<details>
<summary>Voir plus</summary><br>

* Il se peut que le container n'arrive pas à se créer lorsque nous exécutons le ```docker-compose```.
> Cela peut être dû à plusieurs choses ; l'erreur est généralement suffisement détaillée dans l'invite de commande, je vous conseille donc de lire les détails de celle-ci et adapter vos codes en conséquence.

* Il se peut que le container ne se lance pas, et affiche ```exited``` lorsque l'on fait ```docker ps -a```.
> Cela signifie que les commandes (se trouvant dans le docker-compose ou dans le Dockerfile) ou les fichiers copiés à l'intérieur du container ne s'exécutent pas comme prévu - font crash le container. Pour débuguer chaque service, je vous renvoie vers leur documentation au niveau du Troubleshooting ; [[DNS|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-DNS#troubleshooting]], 
 [[Web|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-Web#troubleshooting]], 
[[Réseau interne|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-R%C3%A9seau-interne#troubleshooting]], 
[[Mail|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-Mail#troubleshooting]], 
[[VoIP|https://github.com/indigoua2/ServicesRSX/wiki/Documentation-du-service-VoIP#troubleshooting]].

</details>


<h6>Toutes les sources concernant l'analyse de la documentation du Prototype peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-prototype#analyse-documentation]].</h6>