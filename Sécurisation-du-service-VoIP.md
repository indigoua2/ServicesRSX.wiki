# Analyse de sécurité

## Identification des risques pour le service WEB

Il existe une infinité d'attaques dangereuses pour les services web. Vous retrouverez ci-dessus quelques unes de ces attaques.
<br>

<details> 
<summary>&emsp; DDoS</summary> <br>

Ce type d’attaque n’est pas spécifique à la téléphonie sur IP, elle s’adresse à tous les outils informatisés. Le déni de service distribués, ou DDoS, bombarde un serveur informatique de requêtes erronées. <br>
Le but de l’attaque : paralyser l’application ou l’équipement informatique concerné, pour l’empêcher de répondre aux requêtes de ses utilisateurs, le rendant hors d’usage. <br>
L’application pour la VoIP est simple : les hackers mettent en place un processus automatique, qui va appeler sans cesse le système, et raccrocher. La ligne devient trop occupée pour accepter d’autres appels. (d)

</details>


<details> 
<summary>&emsp; Ecoutes téléphoniques</summary> <br>

La menace la plus évidente, par analogie avec la téléphonie traditionnelle, est peut-être la la possibilité d'écoute clandestine. Alors que l'écoute d'une conversation téléphonique terrestre nécessite une connexion physique (également connue sous le nom de "mise sur écoute"), tout ce qui est nécessaire pour un appel VoIP est que l'attaquant ait la possibilité d'écouter la conversation.
Il suffit que l'attaquant se trouve sur le même réseau que la victime. Cela s'explique par le fait que le trafic VoIP peut être capturé par un "renifleur" qui reçoit tout le trafic sur le réseau, soit en utilisant un mode promiscuous, soit en utilisant un mode d'accès à distance. (b)

Cette méthode existe depuis l’invention de la téléphonie. Comme son nom l’indique, un fraudeur va rejoindre un appel non crypté pendant sa transmission, pour pouvoir récupérer des informations. Ce type d’attaque est souvent utilisée pour le vol d’identité : sans cryptage des appels, toutes les informations sensibles sont susceptibles d’être dévoilées, notamment lors des appels du support client (noms, dates de naissance, etc). (d)

</details>


<details> 
<summary>&emsp; Détournement d'enregistrement</summary> <br>

Détourner un enregistrement d'appel, c'est faire en sorte que les appels entrants destinés à un certain destinataire aillent plutôt à l'attaquant à la place. Il s'agit d'un problème de confidentialité, car l'appelant a confiance dans le fait que que l'autre personne est celle qu'il avait l'intention d'appeler, mais c'est aussi une question d'intégrité, puisque l'appel lui-même est manipulé.

</details>


<details> 
<summary>&emsp; Trafic lié à Internet</summary> <br>

Un système téléphonique VoIP utilise la téléphonie par Internet pour envoyer des informations. Le trafic VoIP qui passe par ces lignes est automatiquement moins sécurisé, et la perte de paquets se produit facilement à cause des renifleurs de paquets qui cherchent à voler des informations.

</details>


<details> 
<summary>&emsp; Falsification d'appels</summary> <br>

</details>


<details> 
<summary>&emsp; logiciels malveillants et les virus</summary> <br>

</details>


<details> 
<summary>&emsp; Vishing</summary> <br>

</details>


<details> 
<summary>&emsp; VOMIT</summary> <br>

</details>


<details> 
<summary>&emsp; SPIT</summary> <br>

</details>



## Justification et contre-mesures mises en place pour le service WEB

<details>
<summary>&emsp; DDoS</summary><br>

Comment l’éviter ? De nombreux protocoles de sécurité existent pour protéger ses infrastructures de communication des hackers. L’un d’entre eux, le SBC ou Session Border Controller, permet d’acheminer et de contrôler les communications selon des règles établies en amont. Il gère le trafic, afin qu’il ne soit jamais sur-sollicité.  (d)

Il est judicieux de séparer votre trafic de données et votre trafic vocal afin qu'une attaque DDoS sur votre système général n'affecte pas nécessairement les communications professionnelles. Cela se fait par le biais du cryptage ou de l'utilisation d'un VPN pour séparer les différents aspects de votre Internet. (c)
Pour que les deux connexions soient totalement séparées, vous pouvez envisager d'utiliser une connexion Internet dédiée à la VoIP. Utilisez également un VLAN, c'est-à-dire un réseau local virtuel spécialement prévu pour le trafic VoIP. Il est ainsi plus facile de déterminer si des flux de données non autorisés se produisent. Pour les utilisateurs de la VoIP qui partagent un réseau étendu (WAN), le cryptage géré est le meilleur moyen d'assurer la sécurité contre les DDoS. (c)

</details>


<details>
<summary>&emsp; Ecoute téléphonique</summary><br>

La menace d'écoute clandestine peut être traitée en utilisant un protocole VoIP crypté.
Les paquets du protocole de transport en temps réel (RTP) peuvent se conformer à un profil spécial appelé Secure RTP (SRTP).
Son mécanisme fondamental est le cryptage symétrique utilisant le standard Advanced Encryption Standard (AES), également connu sous le nom de spécification Rijndael, à l'aide d'une clé maîtresse secrète partagée. Sans cette clé, même un renifleur de paquets ne peut pas écouter car les paquets sont brouillés. (b)

Comment les éviter ? Aujourd’hui, il est très simple de crypter les données et les voix des appels VoIP. 
Le TLS, Transport Layer Security, permet de sécuriser le trafic entrant et sortant entre les personnes appelées. 
Le SRTP, Secure Real-Time Transport Protocol, crypte les paquets de données transmis pendant l’appel pour que les fraudeurs ne puissent pas les décrypter.
Enfin, le VPN, Virtual Private Network, fournit un tunnel sécurisé et crypté, qui permet d’envoyer et recevoir de la donnée en toute sécurité. (d)

</details>


<details>
<summary>&emsp; DDOS</summary><br>

</details>



<h6>Toutes les sources utiles à l'analyse de la sécurisation du service web peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-VoIP]].</h6>