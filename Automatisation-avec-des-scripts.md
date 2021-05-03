### Objectif
Plusieurs scripts ont été créés dans le but de nous "faciliter" la tâche. 
Ils sont détaillés ci-dessous

### Scripts

Plusieurs scripts ont été écrits pour nous permettre, en un seul instant, d'arrêter les conteneurs actifs et de supprimer les images qui leur sont liées.

Parmis les différents scripts vous pouvez retrouvé le script pour arrêter les contenaires docker en [interne](https://github.com/indigoua2/ServicesRSX/blob/main/Scripts/docker-stop-int.sh) et en [externe](https://github.com/indigoua2/ServicesRSX/blob/main/Scripts/docker-stop-ext.sh).

Voici le script pour l'interne : 
```shell
printf "\033[1;31mDOCKER CONTAINERS\033[0m"

printf "\n"

docker ps -a

printf "\n"
printf "\n"
printf "\n"

printf "\033[1;31mSTOP CONTAINER\033[0m"
printf "\n"
docker stop soa-int
docker stop resolver
docker stop database
docker stop erp
docker stop atelier

printf "\n"
printf "\n"

docker images

printf "\033[1;31mEFFACE IMAGES\033[0m"
printf "\n"

docker rmi atelier_atelier
docker rmi services_database
docker rmi services_resolver
docker rmi services_soa-int
docker rmi services_erp

printf "\n"
printf "\n"

printf "\033[1;31mDOCKER IMAGES\033[0m"
printf "\n"
docker images

printf "\033[1;31mDOCKER CONTAINERS\033[0m"
printf "\n"
docker ps -a
```

Voici le script pour l'externe : 
```shell
printf "\033[1;31mDOCKER CONTAINERS\033[0m"

printf "\n"

docker ps -a

printf "\n"
printf "\n"
printf "\n"

printf "\033[1;31mSTOP CONTAINER\033[0m"
printf "\n"
docker stop soa-ext
docker stop web
docker stop mail
docker stop voip

printf "\n"
printf "\n"

docker images

printf "\033[1;31mEFFACE IMAGES\033[0m"
printf "\n"

docker rmi servicesrsx_web-dmz
docker rmi servicesrsx_voip
docker rmi servicesrsx_soa-ext
docker rmi servicesrsx_mail


printf "\n"
printf "\n"

printf "\033[1;31mDOCKER IMAGES\033[0m"
printf "\n"
docker images

printf "\033[1;31mDOCKER CONTAINERS\033[0m"
printf "\n"
docker ps -a
```

### Execution

Pour pouvoir lancer les différents scripts proposées, il faut tout d'abord lui attribué les bonnes `permissions`
 > chmod +x nomfichier.sh

Puis, il suffit de lancer le script de la manière suivante : 
 > ./nomfichier.sh

Un fois ceci est fait, attendez la fin de l'exécution.