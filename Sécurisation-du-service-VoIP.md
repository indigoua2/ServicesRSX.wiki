# Analyse de sécurité

## Identification des risques pour le service VOIP

Vous retrouverez ci-dessus quelques unes des attaques possibles à l'encontre des services VoIP.
<br>

<details> 
<summary>&emsp; Ecoutes téléphoniques</summary> <br>

> La menace la plus évidente, par analogie avec la téléphonie traditionnelle, est la possibilité d'```ECOUTE CLANDESTINE```. <br>
Il suffit que l'attaquant se trouve sur le même réseau que la victime. Cela s'explique par le fait que le trafic VoIP peut être capturé par un "renifleur" qui reçoit tout le trafic sur le réseau, soit en utilisant un mode promiscuous, soit en utilisant un mode d'accès à distance. ([[1|https://www.cs.tufts.edu/comp/116/archive/fall2015/sshaidani.pdf]]) <br><br>
Un fraudeur va donc rejoindre un appel non crypté pendant sa transmission, pour pouvoir récupérer des informations. Ce type d’attaque est souvent utilisée pour le vol d’identité : sans cryptage des appels, toutes les informations sensibles sont susceptibles d’être dévoilées, notamment lors des appels du support client (noms, dates de naissance, etc). ([[2|https://aircall.io/fr/blog/voip-fr/voip-et-securite-les-5-bonnes-pratiques-a-connaitre/]]) <br> <br>
Un type d'écoute est le Voice over Misconfigured Internet Telephones, ou VOMIT. C'est un outil logiciel qui s'empare des paquets de voix et siphonne les informations d'un système téléphonique VoIP. Il ne se contente pas de prélever des données sur le système, mais permet à l'attaquant de recueillir des informations telles que l'origine de l'appel et d'autres données sur l'entreprise. Les informations obtenues grâce à l'écoute clandestine contiennent des mots de passe, des noms d'utilisateur, des numéros de téléphone et des informations bancaires. ([[3|https://getvoip.com/blog/2020/05/06/voip-security/]])
> 
</details>


<details> 
<summary>&emsp; DDoS</summary> <br>

> Le type d’attaque ```DDoS``` n’est pas spécifique à la téléphonie sur IP, elle s’adresse à tous les outils informatisés. Le déni de service distribués, ou DDoS, bombarde un serveur informatique de requêtes erronées. <br>
Le but de l’attaque : paralyser l’application ou l’équipement informatique concerné, pour l’empêcher de répondre aux requêtes de ses utilisateurs, le rendant hors d’usage. <br>
L’application pour la VoIP est simple : les hackers mettent en place un processus automatique, qui va appeler sans cesse le système par exemple, et raccrocher. La ligne devient trop occupée pour accepter d’autres appels. ([[2|https://aircall.io/fr/blog/voip-fr/voip-et-securite-les-5-bonnes-pratiques-a-connaitre/]])
> 
</details>


<details> 
<summary>&emsp; Détournement d'enregistrement</summary> <br>

> ```DETOURNER UN ENREGISTREMENT D'APPEL```, c'est faire en sorte que les appels entrants destinés à un certain destinataire aillent plutôt à l'attaquant à la place. Il s'agit d'un problème de confidentialité, car l'appelant a confiance dans le fait que que l'autre personne est celle qu'il avait l'intention d'appeler, mais c'est aussi une question d'intégrité, puisque l'appel lui-même est manipulé. ([[1|https://www.cs.tufts.edu/comp/116/archive/fall2015/sshaidani.pdf]])
> 
</details>


<details> 
<summary>&emsp; Falsification d'appels</summary> <br>

> La ```FALSIFICATION D'APPELS``` est une attaque au cours de laquelle le pirate tente activement de dégrader la clarté des appels. Il envoie des paquets de données sur le même chemin que celui que utilisé par les vos appels, ce qui entraîne une perte de paquets. Cela signifie que le signal audio sera perturbé par des retards ou des parasites dans le meilleur des cas, ou par de longues périodes de silence dans le pire des cas. ([[3|https://getvoip.com/blog/2020/05/06/voip-security/]])
> 
</details>


<details> 
<summary>&emsp; Vishing</summary> <br>

> Le ```VISHING``` (contraction de VoIP et de phishing) est une attaque qui consiste à mettre en place un système de serveurs composant de façon aléatoire des numéros. Lorsqu'une personne finit par décrocher, elle entend un message, laissé par un serveur vocal se faisant passer pour quelqu'un d'autre. ([[4|https://bfmbusiness.bfmtv.com/01-business-forum/voix-sur-ip-les-5-menaces-qui-pesent-sur-votre-reseau-381864.html]]) <br>
L'usurpation de l'identité de l'appelant permet à ce dernier d'imiter les numéros d'organismes légitimes, puis de laisser un message indiquant qu'une activité suspecte se produit sur un compte de carte de crédit joint, par exemple. L'organisation victime est alors envoyée vers un numéro où elle doit vérifier ses informations d'identification, ce qui implique généralement la divulgation d'informations sensibles. <br>
Le hameçonnage vocal est un hameçonnage basé sur la VoIP, et il est particulièrement difficile à repérer, d'autant plus que les numéros utilisés proviennent généralement de l'extérieur du pays. ([[3|https://getvoip.com/blog/2020/05/06/voip-security/]]) <br> <br>
La différence avec le spam se situe surtout au niveau de l'identification de l'appelant, le numéro pouvant être masqué. ([[4|https://bfmbusiness.bfmtv.com/01-business-forum/voix-sur-ip-les-5-menaces-qui-pesent-sur-votre-reseau-381864.html]])
> 
</details>


<details> 
<summary>&emsp; SPIT</summary> <br>

> ```SPIT```, qui est le spam sur la téléphonie IP, est similaire au spam que nous recevons dans les emails. Les SPIT sont des messages préenregistrés envoyés sur les systèmes téléphoniques VoIP. Ces appels sont surtout une nuisance qui encombre les numéros de téléphone virtuels, mais le spam comporte d'autres risques, comme les virus, les logiciels malveillants et autres attaques malveillantes contre une entreprise. ([[3|https://getvoip.com/blog/2020/05/06/voip-security/]])
> 
</details>


<details> 
<summary>&emsp; Trafic lié à Internet</summary> <br>

> Un système téléphonique VoIP utilise la ```TELEPHONIE PAR INTERNET``` pour envoyer des informations. Le trafic VoIP qui passe par ces lignes est automatiquement moins sécurisé, et la perte de paquets se produit facilement à cause des renifleurs de paquets qui cherchent à voler des informations. ([[3|https://getvoip.com/blog/2020/05/06/voip-security/]])
> 
</details>


## Contre-mesures possibles pour sécuriser le service VOIP

<details>
<summary>&emsp; Contre-mesure Ecoutes téléphoniques</summary><br>

> Solutions pour prévenir les ```écoutes téléphoniques``` :
> 1. Une première solution serait d'utiliser un protocole VoIP crypté. <br>
Les paquets du protocole de transport en temps réel (RTP) peuvent se conformer à un profil spécial appelé Secure RTP (SRTP).
Son mécanisme fondamental est le cryptage symétrique, utilisant le standard Advanced Encryption Standard (AES) à l'aide d'une clé maîtresse secrète partagée. Sans cette clé, même un renifleur de paquets ne peut pas écouter car les paquets sont brouillés. ([[1|https://www.cs.tufts.edu/comp/116/archive/fall2015/sshaidani.pdf]])
> 2. On peut également utiliser TLS (Transport Layer Security), qui permet de sécuriser le trafic entrant et sortant entre les personnes appelées. ([[2|https://aircall.io/fr/blog/voip-fr/voip-et-securite-les-5-bonnes-pratiques-a-connaitre/]])
> 3. Et enfin, le VPN, Virtual Private Network, fournit un tunnel sécurisé et crypté, qui permet d’envoyer et recevoir de la donnée en toute sécurité. ([[2|https://aircall.io/fr/blog/voip-fr/voip-et-securite-les-5-bonnes-pratiques-a-connaitre/]])
> 
</details>


<details>
<summary>&emsp; Contre-mesure DDoS</summary><br>

> Solutions pour prévenir le ```DDoS``` :
> 1. De nombreux protocoles de sécurité existent pour protéger ses infrastructures de communication des hackers. L’un d’entre eux, le SBC ou Session Border Controller, permet d’acheminer et de contrôler les communications selon des règles établies en amont. Il gère le trafic, afin qu’il ne soit jamais sur-sollicité.  ([[2|https://aircall.io/fr/blog/voip-fr/voip-et-securite-les-5-bonnes-pratiques-a-connaitre/]])
> 2. Il est égalemet judicieux de séparer le trafic de données et le trafic vocal, afin qu'une attaque DDoS sur le système général n'affecte pas nécessairement les communications professionnelles. Cela se fait par le biais du cryptage ou de l'utilisation d'un VPN pour séparer les différents aspects d'Internet. ([[3|https://getvoip.com/blog/2020/05/06/voip-security/]])
Pour que les deux connexions soient totalement séparées, il est possible d'envisager d'utiliser une connexion Internet dédiée à la VoIP. 
> 3. On peut aussi utiliser un VLAN, c'est-à-dire un réseau local virtuel spécialement prévu pour le trafic VoIP. Il est ainsi plus facile de déterminer si des flux de données non autorisés se produisent.  ([[3|https://getvoip.com/blog/2020/05/06/voip-security/]])
> 
</details>


<details>
<summary>&emsp; Contre-mesure Falsification d'appels</summary><br>

> Les flux vocaux non cryptés sont beaucoup plus faciles à falsifier. L'authentification et le cryptage des données sont donc essentiels pour empêcher les pirates d'accéder aux appels. Les pratiques sur site contribuent également à réduire l'incidence de la ```falsification```. Les appareils tels que les téléphones IP doivent être protégés contre ce type de manipulation et doivent comporter des codes d'autorisation en dehors des heures de travail. L'association de technologies telles que la blockchain et la VoIP permet d'ajouter une authentification par le protocole d'ouverture de session qui empêche la falsification des appels. ([[3|https://getvoip.com/blog/2020/05/06/voip-security/]])
> 
</details>


<details>
<summary>&emsp; Contre-mesure Vishing</summary><br>

> Pour éviter le vishing, les organismes ciblés doivent vérifier toutes les demandes téléphoniques, même si elles semblent provenir du service informatique de l'organisation. Les agents doivent également être formés pour refuser de divulguer des informations sensibles sans l'autorisation de leurs supérieurs. ([[3|https://getvoip.com/blog/2020/05/06/voip-security/]])
> 
</details>


<details>
<summary>&emsp; Contre-mesure SPIT</summary><br>

> Solutions pour prévenir les ```SPIT``` :
> 1. Une solution VoIP solide permet de s'assurer que le spam n'endommage pas le système téléphonique. Il n'y a pas de moyen d'empêcher totalement le SPIT, mais le fait d'avoir un pare-feu permet d'identifier le spam lorsqu'il arrive et de le contrôler afin qu'il ne submerge pas le système. ([[3|https://getvoip.com/blog/2020/05/06/voip-security/]])
> 2. De plus, on peut également mettre en place de listes de numéros autorisés / non autorisés. 
> 3. Le [[test de Turing|https://en.wikipedia.org/wiki/Turing_test]], par exemple, permet également d’identifier les appels de personnes réelles versus les appels de logiciels générateurs de spams. ([[2|https://aircall.io/fr/blog/voip-fr/voip-et-securite-les-5-bonnes-pratiques-a-connaitre/]])
> 
</details>


<details>
<summary>&emsp; Contre-mesure Trafic lié à internet</summary><br>

> Pour rendre les lignes Internet plus sûres, il est possible d'utiliser une option VPN PME fiable ou un réseau privé virtuel pour envoyer des informations. La mise en place et le fonctionnement de cette solution prennent un certain temps, mais elle garantit la sécurité des informations. ([[3|https://getvoip.com/blog/2020/05/06/voip-security/]])
> 
</details>


## Justification et contre-mesures mises en place pour le service VOIP

Plusieurs éléments ont été mis en place afin d'assurer la sécurité de notre service web. Cela va de scripts complets implémentés à de simples instructions placées dans les fichiers de configuration.

<details>
<summary>Fail2Ban</summary><br>

Afin de protéger le serveur VoIP contre les ```ATTAQUES BRUTE-FORCE```, nous avons mis en place **Fail2Ban**.
Fail2Ban est un outil propre aux systèmes Linux, permettant de se protéger contre les attaques de brute force d’authentification (SSH, Apache, FTP, etc…). <br>
Il est possible de configurer Fail2Ban pour qu’il protège Asterisk, qui n'est donc pas un outil propre à ce dernier. <br>

Dans le cas d’Asterisk, Fail2Ban va analyser les logs d’Asterisk, à la recherche de tentatives de connexions échouées. <br>
Si Fail2Ban détecte plus d’un certain nombre de connexions échouées, il va bloquer l’IP source du client qui tente de se connecter. <br>
Il est bien entendu possible de paramétrer le nombre de connexion menant à un blocage. <br>
De même qu’il est possible de paramétrer le temps de blocage, ou l’intervalle de temps de recherche de Fail2Ban (ex. : bloquer un client pendant 1h après 5 tentatives d’authentifications manquées en 10 min). <br>
Le blocage se fait à l’aide d’une règle IP table. ([[a|https://www.networklab.fr/fail-2-ban/]]) 


La première modification à faire est donc d'installer Fail2Ban et de le démarrer ;
```shell
apt-get install fail2ban
```
```shell
/etc/init.d/fail2ban start
``` 
<br>

Ensuite, dans le fichier _/etc/fail2ban/jail.conf_, nous allons préciser notre IP afin de ne pas nous bloquer nous-même ; nous plaçons donc notre IP en liste blanche :

```shell
[DEFAULT]
ignoreip = 127.0.0.1 172.16.1.4
``` 
<br>

Après cela, nous modifions le fichier _/etc/fail2ban/filter.d/asterisk.conf_ afin le créer le filtre Fail2Ban pour Asterisk. Pour ce faire, nous y insérons les lignes suivantes : 

```shell
[INCLUDES]

[Definition]
failregex = NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Wrong password
        NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - No matching peer found
        NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - No matching peer found
        NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Username/auth name mismatch
        NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Device does not match ACL
        NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Peer is not supposed to register
        NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - ACL error (permit/deny)
        NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Device does not match ACL
        NOTICE.* .*: Registration from '\".*\".*' failed for '<HOST>:.*' - No matching peer found
        NOTICE.* .*: Registration from '\".*\".*' failed for '<HOST>:.*' - Wrong password
        NOTICE.* <HOST> failed to authenticate as '.*'$
        NOTICE.* .*: No registration for peer '.*' \(from <HOST>\)
        NOTICE.* .*: Host <HOST> failed MD5 authentication for '.*' (.*)
        NOTICE.* .*: Failed to authenticate user .*@<HOST>.*
        NOTICE.* .*: <HOST> failed to authenticate as '.*'
        NOTICE.* .*: <HOST> tried to authenticate with nonexistent user '.*'
        VERBOSE.*SIP/<HOST>-.*Received incoming SIP connection from unknown peer

ignoreregex =
``` 
<br>

Et pour finir, nous créons la prison, qui a donc pour but de faire le lien entre le filtre et le fichier de log. C'est également elle qui définit les paramètres de blocage. Dans le fichier _/etc/fail2ban/jail.conf_, nous ajoutons donc : 

```shell
[asterisk-iptables]

enabled  = true
filter   = asterisk
action   = iptables-allports[name=ASTERISK, protocol=all]

logpath  = /var/log/asterisk/messages
maxretry = 5
bantime = 3600
findtime = 120
``` 
(qui spécifie donc un maximum de 5 tentatives manquées en l'espace de 2 minutes ; au-delà, l'utilisateur est bloqué pour 1 heure)

Sources : ([[a|https://www.networklab.fr/fail-2-ban/]]) ([[b|https://unix.stackexchange.com/questions/268357/how-to-configure-fail2ban-with-systemd-journal]]) ([[c|https://sebw.info/index.php?article23/tutoriel-sur-l-installation-et-la-configuration-de-fail2ban]])

</details>


<details>
<summary>Sécurisation des appels</summary><br>

<details>
<summary>&emsp; TLS</summary><br>

Afin de sécuriser le flux SIP (la signalisation), nous avons mis en place ```TLS``` (Transport Layer Security). <br><br>

Nous allons commencer par créer des clés pour Asterisk et les clients qui profiteront du chiffrement (tous, dans notre cas).<br>
Ensuite, nous allons autoriser Asterisk à utiliser TLS pour les échanges SIP.

1. Pour commencer, nous créons donc le dossier _/etc/asterisk/keys_, dans lequel nous placerons les clés.
2. Ensuite, nous créons le script _ast_tls_cert__, qui provient de cette [[page-ci|https://github.com/asterisk/asterisk/blob/master/contrib/scripts/ast_tls_cert]]. Ce dernier va nous permettre de créer les clés.

<details>
<summary>&emsp;&emsp; Configuration</summary><br>

```shell
#!/bin/sh -e
DEFAULT_ORG="Asterisk"
DEFAULT_CA_CN="Asterisk Private CA"
DEFAULT_CLIENT_CN="asterisk"
DEFAULT_SERVER_CN=`hostname -f`

# arguments
# $1 "ca" if we are to generate a CA cert
# $2 alternate config file name (for ca)
# $3 alternate common name
# $4 alternate org name
create_config () {
	if [ "$1" = "ca" ]
	then
castring="
[ext]
basicConstraints=CA:TRUE"
	fi

cat > ${2:-"${CONFIG_FILE}"} << EOF
[req]
distinguished_name = req_distinguished_name
prompt = no
[req_distinguished_name]
CN=${3:-"${COMMON_NAME}"}
O=${4:-"${ORG_NAME}"}
${castring}
EOF
}

create_ca () {
	echo "Creating CA key ${CAKEY}"
	openssl genrsa -des3 -out ${CAKEY} 4096 > /dev/null
	if [ $? -ne 0 ];
	then
		echo "Failed"
		exit 1
	fi
	echo "Creating CA certificate ${CACERT}"
	openssl req -new -config ${CACFG} -x509 -days 365 -key ${CAKEY} -out ${CACERT} > /dev/null
	if [ $? -ne 0 ];
	then
		echo "Failed"
		exit 1
	fi
}

create_cert () {
	local base=${OUTPUT_DIR}/${OUTPUT_BASE}
	echo "Creating certificate ${base}.key"
	openssl genrsa -out ${base}.key ${KEYBITS:-2048} > /dev/null
	if [ $? -ne 0 ];
	then
		echo "Failed"
		exit 1
	fi
	echo "Creating signing request ${base}.csr"
	openssl req -batch -new -config ${CONFIG_FILE} -key ${base}.key -out ${base}.csr > /dev/null
	if [ $? -ne 0 ];
	then
		echo "Failed"
		exit 1
	fi
	echo "Creating certificate ${base}.crt"
	openssl x509 -req -days 365 -in ${base}.csr -CA ${CACERT} -CAkey ${CAKEY} -set_serial 01 -out ${base}.crt > /dev/null
	if [ $? -ne 0 ];
	then
		echo "Failed"
		exit 1
	fi
	echo "Combining key and crt into ${base}.pem"
	cat ${base}.key > ${base}.pem
	cat ${base}.crt >> ${base}.pem
}

usage () {
cat << EOF
This script is useful for quickly generating self-signed CA, server, and client
certificates for use with Asterisk. It is still recommended to obtain
certificates from a recognized Certificate Authority and to develop an
understanding how SSL certificates work. Real security is hard work.
OPTIONS:
  -h  Show this message
  -m  Type of cert "client" or "server". Defaults to server.
  -f  Config filename (openssl config file format)
  -c  CA cert filename (creates new CA cert/key as ca.crt/ca.key if not passed)
  -k  CA key filename
  -b  The desired size of the private key in bits. Default is 2048.
  -C  Common name (cert field)
        This should be the fully qualified domain name or IP address for
        the client or server. Make sure your certs have unique common
        names.
  -O  Org name (cert field)
        An informational string (company name)
  -o  Output filename base (defaults to asterisk)
  -d  Output directory (defaults to the current directory)
Example:
To create a CA and a server (pbx.mycompany.com) cert with output in /tmp:
  ast_tls_cert -C pbx.mycompany.com -O "My Company" -d /tmp
This will create a CA cert and key as well as asterisk.pem and the the two
files that it is made from: asterisk.crt and asterisk.key. Copy asterisk.pem
and ca.crt somewhere (like /etc/asterisk) and set tlscertfile=/etc/asterisk.pem
and tlscafile=/etc/ca.crt. Since this is a self-signed key, many devices will
require you to import the ca.crt file as a trusted cert.
To create a client cert using the CA cert created by the example above:
  ast_tls_cert -m client -c /tmp/ca.crt -k /tmp/ca.key -C phone1.mycompany.com \\
    -O "My Company" -d /tmp -o joe_user
This will create client.crt/key/pem in /tmp. Use this if your device supports
a client certificate. Make sure that you have the ca.crt file set up as
a tlscafile in the necessary Asterisk configs. Make backups of all .key files
in case you need them later.
EOF
}

if ! type openssl >/dev/null 2>&1
then
	echo "This script requires openssl to be in the path"
	exit 1
fi

OUTPUT_BASE=asterisk # Our default cert basename
CERT_MODE=server
ORG_NAME=${DEFAULT_ORG}

while getopts "hf:c:k:o:d:m:C:O:b:" OPTION
do
	case ${OPTION} in
		h)
			usage
			exit 1
			;;
		f)
			CONFIG_FILE=${OPTARG}
			;;
		c)
			CACERT=${OPTARG}
			;;
		k)
			CAKEY=${OPTARG}
			;;
		b)
			KEYBITS=${OPTARG}
			;;
		o)
			OUTPUT_BASE=${OPTARG}
			;;
		d)
			OUTPUT_DIR=${OPTARG}
			;;
		m)
			CERT_MODE=${OPTARG}
			;;
		C)
			COMMON_NAME=${OPTARG}
			;;
		O)
			ORG_NAME=${OPTARG}
			;;
		?)
			usage
			exit
			;;
	esac
done

if [ -z "${OUTPUT_DIR}" ]
then
	OUTPUT_DIR=.
else
	mkdir -p "${OUTPUT_DIR}"
fi

umask 177

case "${CERT_MODE}" in
	server)
		COMMON_NAME=${COMMON_NAME:-"${DEFAULT_SERVER_CN}"}
		;;
	client)
		COMMON_NAME=${COMMON_NAME:-"${DEFAULT_CLIENT_CN}"}
		;;
	*)
		echo
		echo "Unknown mode. Exiting."
		exit 1
		;;
esac

if [ -z "${CONFIG_FILE}" ]
then
	CONFIG_FILE="${OUTPUT_DIR}/tmp.cfg"
	echo
	echo "No config file specified, creating '${CONFIG_FILE}'"
	echo "You can use this config file to create additional certs without"
	echo "re-entering the information for the fields in the certificate"
	create_config
fi

if [ -z ${CACERT} ]
then
	CAKEY=${OUTPUT_DIR}/ca.key
	CACERT=${OUTPUT_DIR}/ca.crt
	CACFG=${OUTPUT_DIR}/ca.cfg
	if [ ! -r "$CAKEY" ] &&  [ ! -r "$CACFG" ]; then
		create_config ca "${CACFG}" "${DEFAULT_CA_CN}" "${DEFAULT_CA_ORG}"
	fi
	if  [ ! -r "$CACERT" ]; then
		create_ca
	fi
else
	if [ -z ${CAKEY} ]
	then
		echo "-k must be specified if -c is"
		exit 1
	fi
fi

create_cert
```
</details>

3. Nous exécutons donc ensuite ce script (il est nécessaire qu'il possède les bonnes permissions ; ```chmod a+x ast_tls_cert```), qui va créer un **certificat self-signed pour l’autorité de certificat**, un **certificat pour le serveur Asterisk**, une **clé privée pour l’autorité de certificat** et une **clé pour Asterisk**.<br>
Nous partons du principe que nous nous trouvons actuellement dans le répertoire ```asterisk```, et que le script s'y trouve également ;

```shell
./ast_tls_cert -C asterisk.networklab.com -O "NetworkLab" -d ./keys
```

4. Nous créons ensuite les clés et certificats pour les clients, et ce, pour chacun d'entre eux ;

<details>
<summary>&emsp;&emsp; Commandes</summary><br>

```shell
./ast_tls_cert -m client -c ./keys/ca.crt -k ./keys/ca.key -C phone100.networklab.com \ 
-O "NetworkLab" -d ./keys -o 100
```
```shell
./ast_tls_cert -m client -c ./keys/ca.crt -k ./keys/ca.key -C phone105.networklab.com \ 
-O "NetworkLab" -d ./keys -o 105
```
```shell
./ast_tls_cert -m client -c ./keys/ca.crt -k ./keys/ca.key -C phone200.networklab.com \ 
-O "NetworkLab" -d ./keys -o 200
```
```shell
./ast_tls_cert -m client -c ./keys/ca.crt -k ./keys/ca.key -C phone201.networklab.com \ 
-O "NetworkLab" -d ./keys -o 201
```
```shell
./ast_tls_cert -m client -c ./keys/ca.crt -k ./keys/ca.key -C phone202.networklab.com \ 
-O "NetworkLab" -d ./keys -o 202
```
```shell
./ast_tls_cert -m client -c ./keys/ca.crt -k ./keys/ca.key -C phone300.networklab.com \ 
-O "NetworkLab" -d ./keys -o 300
```
```shell
./ast_tls_cert -m client -c ./keys/ca.crt -k ./keys/ca.key -C phone301.networklab.com \ 
-O "NetworkLab" -d ./keys -o 301
```
```shell
./ast_tls_cert -m client -c ./keys/ca.crt -k ./keys/ca.key -C phone302.networklab.com \ 
-O "NetworkLab" -d ./keys -o 302
```
```shell
./ast_tls_cert -m client -c ./keys/ca.crt -k ./keys/ca.key -C phone400.networklab.com \ 
-O "NetworkLab" -d ./keys -o 400
```
```shell
./ast_tls_cert -m client -c ./keys/ca.crt -k ./keys/ca.key -C phone1.networklab.com \ 
-O "NetworkLab" -d ./keys -o 1
```
</details>

5. Ensuite, nous configurons Asterisk pour autoriser l'utilisation de TLS, en commençant par modifier _sip.conf_ en y ajoutant les lignes suivantes :
```shell
[general]
tlsenable=yes
tlsbindaddr=0.0.0.0
tlscertfile=/etc/asterisk/keys/asterisk.pem
tlscafile=/etc/asterisk/keys/ca.crt
tlscipher=ALL
tlsclientmethod=tlsv1
```

6. Et pour finir, il faut modifier le fichier _users.conf_ en y ajoutant, pour chaque client concerné par le TLS, les lignes suivantes : 
```shell
transport=tls
```

<details>
<summary>&emsp;&emsp; Exemple</summary>

```shell 
[101](default_template)
fullname = User Test
username = utest
secret=password
mailbox = 101
transport=tls
```
</details>

7. Maintenant que TLS est implémenté, il faut configurer les postes clients. Pour ce faire, le client doit posséder 2 fichiers, _ca.crt_ et _client.pem_ où client est le numéro client. <br>
Dans le logiciel client, il faut préciser l'adresse du serveur Asterisk comme proxy, spécifier le port 5061 et forcer le TLS. Pour finir, il faut placer les 2 fichiers cités ci-dessus, le _.pem_ dans le ```Fichier de certification```, et le _.crt_ dans le ```Fichier d'autorité de certification```.

<br>
Sources : ([[a|https://www.networklab.fr/chiffrement-des-appels/ ]]) ([[b|https://github.com/asterisk/asterisk/blob/master/contrib/scripts/ast_tls_cert]])

<br>
</details>

<details>
<summary>&emsp; SRTP</summary><br>

Afin de sécuriser le flux RTP (la voix), nous avons mis en place ```SRTP``` (Secure Real-time Transport Protocol). <br><br>

Pour ce faire, nous allons simplement ajouter le support SRTP à Asterisk via un module.<br>

1. Il est tout d'abord nécessaire d'installer la librairie SRTP, via l'adresse suivante : ```https://github.com/cisco/libsrtp/releases```, et de dézipper le dossier téléchargé. 

2. Après ça, depuis le dossier _/libsrtp-2.3.0_, nous installons la librairie grâce aux commandes suivantes :
```shell
./configure CFLAGS=-fPIC --prefix=/usr 
```
```shell
make 
```
```shell
make install
```

3. Il faut ensuite se rendre dans le dossier qui contient les configurations d'Asterisk, _/usr/local/src/asterisk-16.9.0/_, et relancer ce dernier, afin qu'il puisse prendre en charge SRTP, et ce, grâce aux commandes suivantes : 
```shell
make clean 
```
```shell
./configure
```
```shell
make
```
```shell
make install
```

4. Une fois cela fait, il est nécessaire de charger le module SRTP dans Asterisk, via les commandes suivantes : 
```shell
asterisk –rv
```
```shell
module load res_srtp.so
```

5. Et pour finir, il faut modifier le fichier _users.conf_ en y ajoutant, pour chaque client concerné par le SRTP, les lignes suivantes : 
```shell
encryption=yes
```

<details>
<summary>&emsp;&emsp; Exemple</summary>

```shell 
[101](default_template)
fullname = User Test
username = utest
secret=password
mailbox = 101
transport=tls
encryption=yes
```
</details>

6. Maintenant que SRTP est implémenté, il faut configurer les postes clients. Pour ce faire, dans le logiciel client utilisé, il suffit de préciser que nous souhaitons utiliser le SRTP encryption.


<br>
Sources : ([[a|https://www.networklab.fr/chiffrement-des-appels/]]) ([[b|https://github.com/cisco/libsrtp#installing-and-building-libsrtp]])
([[c|https://github.com/cisco/libsrtp/releases/tag/v2.3.0]])

</details>

</details>


<h6>Toutes les sources utiles à l'analyse de la sécurisation du service voip peuvent être retrouvées [[ici|https://github.com/indigoua2/ServicesRSX/wiki/Sources-analyses-VoIP#analyse-s%C3%A9curit%C3%A9]].</h6>