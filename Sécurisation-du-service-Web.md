# Analyse de sécurité

## Identification des risques pour le service WEB

<details> 
<summary>Voir plus</summary>

On retrouve plusieurs types d'attaques contre les services WEB  : 

**L'injection SQL** est une vulnérabilité qui permet à l'attaquant d'envoyer ou d'"injecter" des instructions SQL de manière malveillante et malencontreuse dans le code SQL programmé pour la manipulation de la base de données, ce qui mettrait en danger toutes les données stockées. L'objectif de cette attaque est de pouvoir modifier le comportement de nos requêtes par le biais de paramètres indésirables, ce qui permet de falsifier des identités, d'obtenir et de divulguer des informations de la base de données.

**Cross-Site Scripting (XSS)**, il s'agit d'une vulnérabilité ou, plutôt, d'un ensemble de vulnérabilités, qui permettent, en utilisant les paramètres d'entrée de l'application, de modifier et d'ajouter du code à celle-ci.

> Ces vulnérabilités se trouvent sur le serveur, mais sont destinées à attaquer le client.

> En général, il est nécessaire que le client suive un lien dans l'application, dans lequel un paramètre a été modifié, pour permettre l'ajout de code, qui sera exécuté dans le navigateur du client.

Lors de la navigation sur des pages **HTTP**, toutes les informations échangées entre notre appareil et le serveur du site peuvent être interceptées. Cela signifie que lors de la saisie de noms d'utilisateur, de mots de passe ou du remplissage de formulaires, par exemple, toutes ces données peuvent être compromises.

Une page HTTP ne chiffre pas le contenu. Tout ce qui est envoyé est exposé à l'interception par des intrus disposant des connaissances nécessaires. Logiquement, cela affecte notre vie privée et notre sécurité.

</details>

## Contre-mesures possibles pour sécuriser le service WEB

<details>
<summary>Voir plus</summary>

**Attribution de droits minimums à l'utilisateur qui se connectera à la base de données.**

L'utilisateur que nous utilisons pour nous connecter à la base de données à partir de notre code doit avoir les bons privilèges pour effectuer les actions dont nous avons besoin. N'utilisez jamais un utilisateur root ayant accès à toutes les bases de données, car cela faciliterait l'accès des pirates à toutes les informations.

**Une connexion HTTP standard sur Internet** peut facilement être détournée. L'objectif d'une connexion HTTPS est d'empêcher cela : crypter les données pour garantir une transmission sécurisée des données. La transmission est cryptée et le serveur est authentifié.

Lorsqu'un utilisateur clique sur un lien ou confirme une entrée URL dans la barre d'adresse avec le bouton Enter, le navigateur établit une connexion. Le serveur présente un certificat qui l'authentifie comme un fournisseur authentique et de confiance. Une fois que le client a vérifié l'authenticité, il envoie une clé de session qui ne peut être lue que par le serveur. Sur la base de ces données clés, le cryptage peut maintenant être effectué. Normalement, un certificat SSL est utilisé.

</details>

## Justification et contre-mesures mises en place pour le service WEB

<details> 
<summary>Voir plus</summary>

Pour le web, l'utilisation de HTTPS est indispensable.

L'utilisation de HTTPS ne nécessite pas l'installation de logiciels supplémentaires. Cela signifie qu'il peut être utilisé sans restriction par n'importe qui. L'authentification par un certificat inspire également confiance aux clients potentiels.

> Nous avons dû créer les certificats nous-mêmes.

Au niveau de la base de données, les accès donnés aux utilisateurs sont MINIMAUX, afin de protéger les données de ces derniers.
</details>
