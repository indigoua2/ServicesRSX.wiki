COMMANDES

	docker ps -a
		vérifier si il y a des containers qui tournent (si up, besoin d'abord de stopper avant de supprimer)

	docker stop nom_container
		stop le container 
		
	docker rm nom_container 
		supprime le container 
		
	docker images 
		afficher les images 

	docker rmi nom_image 
		supprime l'image
		
	docker-compose up -d 
		démarrer tous les volumes/containers qui se trouvent le dans le docker compose
		
	docker exec -ti source ping destination
		faire un ping de la source vers la destination

	docker-compose -f filename.yml up -d
		pour lancer le dockercompose avec le filename précisé