# Checklist Manuelle
## Général 
### Voir les ports ouverts
 
<details>
<summary>&emsp;Voir plus</summary><br>

Commande :
```shell
nmap ns.l2-1.ephec-ti.be
```
Réponse attendue :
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
 

## DNS externe
### Interroger le serveur DNS concernant un DNS particulier
 
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
dig ns.l2-1.ephec-ti.be
```
Réponse attendue :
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
 
### Tester l'accessibilité du DNS
  
<details>
<summary>&emsp; Voir plus</summary><br>

Commande :
```shell
ping -c 4 ns.l2-1.ephec-ti.be
```
Réponse attendue :
```shell 
--- ns.l2-1.ephec-ti.be ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 38ms
rtt min/avg/max/mdev = 0.038/0.040/0.043/0.004 ms
```
</details>
  
## Web
### Vérifier l'accessibilité d'une page
 
<details>
<summary>&emsp;Voir plus</summary><br>
 
Commande : 
```
 curl http://www.l2-1.ephec-ti.be 
```
Réponse attendue : 
```html
<html>
	<head>
	</head>
	<body>
		<h1> WWW site statique </h1>
	</body>
</html>
```
 
</details>
 
### Vérification du certificat SSL
 
<details>
<summary>&emsp;Voir plus</summary><br>
 
Commande : 
```
openssl s_client -connect www.l2-1.ephec-ti.be:443
```
Réponse attendue : 
```
CONNECTED(00000003)
depth=2 C = US, O = Internet Security Research Group, CN = ISRG Root X1
verify return:1
depth=1 C = US, O = Let's Encrypt, CN = R3
verify return:1
depth=0 CN = coach.l2-1.ephec-ti.be
verify return:1
---
Certificate chain
 0 s:CN = coach.l2-1.ephec-ti.be
   i:C = US, O = Let's Encrypt, CN = R3
 1 s:C = US, O = Let's Encrypt, CN = R3
   i:C = US, O = Internet Security Research Group, CN = ISRG Root X1
 2 s:C = US, O = Internet Security Research Group, CN = ISRG Root X1
   i:O = Digital Signature Trust Co., CN = DST Root CA X3
---
Server certificate
-----BEGIN CERTIFICATE-----
MIIFMjCCBBqgAwIBAgISBI7tnrF9Q5nTR1HYCTEzYZOkMA0GCSqGSIb3DQEBCwUA
MDIxCzAJBgNVBAYTAlVTMRYwFAYDVQQKEw1MZXQncyBFbmNyeXB0MQswCQYDVQQD
EwJSMzAeFw0yMTA1MTcxMzEzNDRaFw0yMTA4MTUxMzEzNDRaMCExHzAdBgNVBAMT
FmNvYWNoLmwyLTEuZXBoZWMtdGkuYmUwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAw
ggEKAoIBAQDu0G/NDH4CWUrNGZBerBoKPoM3AiYoy/I1eDWv6+S95BzuUCOoN+fZ
7OxxJQrRCL90pc9hyozlHJ2JRaa7DW92ybTq5bYwseXUX+H6iBXdfTCkncnviRfF
AP+DW8rf59+bHNJFIkQd+LOxNgkf/d9mXuFUKkm+MXsrgxjVk/KgzwIdBzCxKcp/
OOeauSzFIU9eg8bN9d4R2h7Rp81B2YTn7IQPdFppRg/EfNcO9Xri7jfFBet9DCkY
9QaxZGsvZsJqZ6cbHp/s1HUagYrURflCRXC9AGZUJ+fegAEIK7SbPMbaiQ/7MqMo
tBS7/90I4Nv70NB9LktGUO5KO+jcYoVFAgMBAAGjggJRMIICTTAOBgNVHQ8BAf8E
BAMCBaAwHQYDVR0lBBYwFAYIKwYBBQUHAwEGCCsGAQUFBwMCMAwGA1UdEwEB/wQC
MAAwHQYDVR0OBBYEFN8RclMX61oZYhlPff65+aToEVi4MB8GA1UdIwQYMBaAFBQu
sxe3WFbLrlAJQOYfr52LFMLGMFUGCCsGAQUFBwEBBEkwRzAhBggrBgEFBQcwAYYV
aHR0cDovL3IzLm8ubGVuY3Iub3JnMCIGCCsGAQUFBzAChhZodHRwOi8vcjMuaS5s
ZW5jci5vcmcvMCEGA1UdEQQaMBiCFmNvYWNoLmwyLTEuZXBoZWMtdGkuYmUwTAYD
VR0gBEUwQzAIBgZngQwBAgEwNwYLKwYBBAGC3xMBAQEwKDAmBggrBgEFBQcCARYa
aHR0cDovL2Nwcy5sZXRzZW5jcnlwdC5vcmcwggEEBgorBgEEAdZ5AgQCBIH1BIHy
APAAdQD2XJQv0XcwIhRUGAgwlFaO400TGTO/3wwvIAvMTvFk4wAAAXl6rO4LAAAE
AwBGMEQCIQDFTXsEmd/1I/IAA8SG88MxaON3NajsC/sPLbN/zqXdCQIfOOtNTYth
EYzZabuARiUCkMckcyUU1OCjUdxip9/NTgB3AESUZS6w7s6vxEAH2Kj+KMDa5oK+
2MsxtT/TM5a1toGoAAABeXqs8B8AAAQDAEgwRgIhAPSr8B42Zl5mt7Hp93+esX07
EQltIQB2AJwJjyqrVsOTAiEA7acwKHPESnbDoAeL/Mp+LfkrLof79scsnHolHDcE
bUMwDQYJKoZIhvcNAQELBQADggEBACkC3JII8CdpuKTQtySVKT64HDOU6Wv6vkEW
zUA2PAlJhdTqOe7yGD3qcsDZOg22OkfHhJMIyIA9J0mXZmCXe3k3HMMbST6bFYhO
f9SXsHnkMl/DGlno9C43Ks8i4iByHjKoTJzT6qZdlHI8OAbFS0jMJ1fQRpAVmyYx
77YpkcMpPTymen9njHcq58t7+rxoF3fhcRuntgQHqcDTAIpbSP8lXk/WKT4C2HmJ
QQ6eA1rJI06+PiP7oAElzEGM1qdMGfIG6nFBGlF4zGyaRC+Km/Eri7q/Iv2uintU
vi7mmOoBK6NXfSAbzuu8X07F6CbqhWn9l2eDfyHIy0yF4o+WiEI=
-----END CERTIFICATE-----
subject=CN = coach.l2-1.ephec-ti.be

issuer=C = US, O = Let's Encrypt, CN = R3

---
No client certificate CA names sent
Peer signing digest: SHA256
Peer signature type: RSA-PSS
Server Temp Key: X25519, 253 bits
---
SSL handshake has read 4586 bytes and written 392 bytes
Verification: OK
---
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Server public key is 2048 bit
Secure Renegotiation IS NOT supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
Early data was not sent
Verify return code: 0 (ok)
---
---
Post-Handshake New Session Ticket arrived:
SSL-Session:
    Protocol  : TLSv1.3
    Cipher    : TLS_AES_256_GCM_SHA384
    Session-ID: 484562E724034DDB124947211BEC3B2E49FC301E934482AAD83ADF32331CCE11
    Session-ID-ctx:
    Resumption PSK: FA400B8E4F36E4B9C1969BE8259B95B9B15080F658CEA2F3C8C777FC5866DF3D46650B9C5D2C8E17935AEA282BC1894C
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    TLS session ticket lifetime hint: 86400 (seconds)
    TLS session ticket:
    0000 - 87 51 e9 3f ed 30 c1 4f-5c 83 ca 67 72 e6 07 b4   .Q.?.0.O\..gr...
    0010 - 72 a2 75 8e 2b 2c bb 9a-c7 c5 17 97 df 33 f4 1b   r.u.+,.......3..

    Start Time: 1622136425
    Timeout   : 7200 (sec)
    Verify return code: 0 (ok)
    Extended master secret: no
    Max Early Data: 0
---
read R BLOCK
---
Post-Handshake New Session Ticket arrived:
SSL-Session:
    Protocol  : TLSv1.3
    Cipher    : TLS_AES_256_GCM_SHA384
    Session-ID: 6111B6E7F279A66F1500652536939ACFFF692F44EBF84B6A0AA4227BC928F9F5
    Session-ID-ctx:
    Resumption PSK: 225A2755059E8CE36290F2ABDD3CBFF9B0D4CCCD701DD098C84900D932748BD2F4B442895C128EFFAC3C2F2D904AA6BE
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    TLS session ticket lifetime hint: 86400 (seconds)
    TLS session ticket:
    0000 - 8c 34 5b 19 e9 64 55 08-21 2b 90 19 50 3a 8f ad   .4[..dU.!+..P:..
    0010 - 47 c9 78 0f a5 d3 c9 6e-0a d2 8f 59 e6 33 3a fc   G.x....n...Y.3:.

    Start Time: 1622136425
    Timeout   : 7200 (sec)
    Verify return code: 0 (ok)
    Extended master secret: no
    Max Early Data: 0
---
```
 
</details>
 

## Mail
### Tester l'accessibilité du serveur mail (MX du DNS)
 
<details>
<summary>&emsp; Voir plus</summary><br>

Commande : 
```
 nslookup -q=mx 135.125.101.200
```
Réponse attendue : 
```shell
Server:         213.186.33.99
Address:        213.186.33.99#53

Non-authoritative answer:
200.101.125.135.in-addr.arpa    name = mail.l2-1.ephec-ti.be.

Authoritative answers can be found from:
```
 
</details>
 
# Checklist automatique

La plupart des commandes ci-dessus ont été reprises dans un [script](https://github.com/indigoua2/ServicesRSX/blob/main/Scripts/checklist.sh) et comparées aux réponses attendue afin d'obtenir un état général de tout nos services (accessible ou non), une fois le script lancé, voici ce que nous recevons comme réponse : 
 
<details>
 
```
135.125.101.200
DISPONIBILITÉ DU SERVICE DNS EXTERNE
success
ns.l2-1.ephec-ti.be ==> 1 DNS ACTIF
Page WWW accessible
Page B2B accessible
depth=2 C = US, O = Internet Security Research Group, CN = ISRG Root X1
verify return:1
depth=1 C = US, O = Let's Encrypt, CN = R3
verify return:1
depth=0 CN = coach.l2-1.ephec-ti.be
verify return:1
R
RENEGOTIATING
139784741893248:error:1420410A:SSL routines:SSL_renegotiate:wrong ssl version:../ssl/ssl_lib.c:2133:
Server:         213.186.33.99
Address:        213.186.33.99#53

Non-authoritative answer:
200.101.125.135.in-addr.arpa    name = mail.l2-1.ephec-ti.be.

Authoritative answers can be found from:

Le service mail est disponible
CONNECTED(00000003)
write:errno=0
---
no peer certificate available
---
No client certificate CA names sent
---
SSL handshake has read 0 bytes and written 313 bytes
Verification: OK
---
New, (NONE), Cipher is (NONE)
Secure Renegotiation IS NOT supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
Early data was not sent
Verify return code: 0 (ok)
---
```
 
</details>
