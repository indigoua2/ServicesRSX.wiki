# Général 

* #### Voir les ports ouverts
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
nmap ns.l2-1.ephec-ti.be
```

Réponse :
```shell 
Starting Nmap 7.70 ( https://nmap.org/ ) at 2021-05-17 07:28 UTC
Nmap scan report for ns.l2-1.ephec-ti.be (135.125.101.200)
Host is up (0.00014s latency).
rDNS record for 135.125.101.200: vps-73b8eff9.vps.ovh.net
Not shown: 989 closed ports
PORT     STATE SERVICE
22/tcp   open  ssh
25/tcp   open  smtp
53/tcp   open  domain
80/tcp   open  http
110/tcp  open  pop3
143/tcp  open  imap
443/tcp  open  https
465/tcp  open  smtps
587/tcp  open  submission
993/tcp  open  imaps
5060/tcp open  sip

Nmap done: 1 IP address (1 host up) scanned in 7.15 seconds
```
</details>


* #### Vérifier l'ouverture du port 22 (SSH)
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
nmap  -p 22 $1 &>/dev/null && echo "success" || echo "fail"
```

Réponse :
```shell 
success
```
</details>



# DNS externe

* #### Permet d'interroger le serveur DNS concernant un DNS particulier
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
dig ns.l2-1.ephec-ti.be
```

Réponse :
```shell 
; <<>> DiG 9.11.5-P4-5.1+deb10u5-Debian <<>> ns.l2-1.ephec-ti.be
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 30325
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;ns.l2-1.ephec-ti.be.        IN    A

;; ANSWER SECTION:
ns.l2-1.ephec-ti.be.    86400    IN    A    135.125.101.200

;; Query time: 30 msec
;; SERVER: 213.186.33.99#53(213.186.33.99)
;; WHEN: Mon May 17 07:10:18 UTC 2021
;; MSG SIZE  rcvd: 64
```
</details>


* #### Tester l'accessibilité du DNS 
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
ping -c 4 ns.l2-1.ephec-ti.be
```

Réponse :
```shell 
--- ns.l2-1.ephec-ti.be ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 38ms
rtt min/avg/max/mdev = 0.038/0.040/0.043/0.004 ms
```
</details>


* #### Tester l'ouverture du port 53 (BIND)
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
nmap  -p 53 $1 &>/dev/null && echo "success" || echo "fail"
```

Réponse :
```shell 
success
```
</details>



# Web

* #### Tester l'ouverture du port 443 (HTTPS)
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
nmap  -p 443 $1 &>/dev/null && echo "success" || echo "fail"
```

Réponse :
```shell 
success
```
</details>


# Mail

* #### Tester l'ouverture du port 143 (IMAP)
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
nmap  -p 143 $1 &>/dev/null && echo "success" || echo "fail"
```

Réponse :
```shell 
success
```
</details>


* #### Tester l'ouverture du port 993 (IMAPS)
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
nmap  -p 993 $1 &>/dev/null && echo "success" || echo "fail"
```

Réponse :
```shell 
success
```
</details>


* #### Tester l'ouverture du port 25 (SMTP)
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
nmap  -p 25 $1 &>/dev/null && echo "success" || echo "fail" 
```

Réponse :
```shell 
success
```
</details>


* #### Tester l'ouverture du port 220 (IMAP3)
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
nmap  -p 220 $1 &>/dev/null && echo "success" || echo "fail"
```

Réponse :
```shell 
success
```
</details>


* #### Tester l'ouverture du port 465 (SMTPS)
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
nmap  -p 465 $1 &>/dev/null && echo "success" || echo "fail"
```

Réponse :
```shell 
success
```
</details>


* #### Tester l'ouverture du port 110 (POP)
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
nmap  -p 110 $1 &>/dev/null && echo "success" || echo "fail"
```

Réponse :
```shell 
success
```
</details>


* #### Récupérer le MX du DNS
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
nslookup -q=mx l2-1.ephec-ti.be
```

Réponse :
```shell 
Server:        213.186.33.99
Address:    213.186.33.99#53

Non-authoritative answer:
l2-1.ephec-ti.be    mail exchanger = 10 mail.l2-1.ephec-ti.be.
```
</details>



