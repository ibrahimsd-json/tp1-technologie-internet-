COMPTE RENDU TP1 - TECHNOLOGIE INTERNET
ROUTAGE STATIQUE SOUS GNS3

Auteur : Ibrahim Stephen Diouf
Classe : L2SRT B
Module : Technologie Internet
Outils : GNS3 2.2.61, Cisco IOS 12.4, VPCS 0.6.2, PuTTY, Wireshark
Rapport PDF : Compte Rendu TP1- Technologie Internet.pdf

1. PRESENTATION DU PROJET


Ce TP consiste a concevoir, configurer et valider un reseau multi-sites avec routage statique sous GNS3.
Le bloc d'adressage 196.1.95.0/24 est decoupe en VLSM pour adresser trois sites distants :
- LAN DSTI : 196.1.95.0/25
- LAN DGAE : 196.1.95.128/26
- LAN DGO  : 196.1.95.192/27

Les trois routeurs sont interconnectes en topologie triangle par des liaisons WAN series HDLC.


2. OBJECTIFS


- Maitriser le decoupage VLSM.
- Configurer les interfaces LAN FastEthernet et WAN Serial avec horloge.
- Deployer un routage statique complet entre les trois sites.
- Verifier la connectivite avec ping, trace et show ip route.
- Analyser les trames avec Wireshark (ARP, ICMP, HDLC, SLARP, CDP).


3. ADAPTATION DES INTERFACES SOUS GNS3


Interface demandee dans l'enonce     Interface reelle GNS3     Role
fa0/0                                FastEthernet0/0 (f0/0)    Liaison LAN
s1/0                                 Serial2/0 (s2/0)          Liaison WAN
s1/1                                 Serial2/1 (s2/1)          Liaison WAN


4. PLAN D'ADRESSAGE IP VLSM


LAN DSTI (196.1.95.0/25)
- R-DSTI f0/0 : 196.1.95.1/25
- PC1 e0      : 196.1.95.2/25     passerelle 196.1.95.1
- PC2 e0      : 196.1.95.126/25   passerelle 196.1.95.1

LAN DGAE (196.1.95.128/26)
- R-DGAE f0/0 : 196.1.95.129/26
- PC3 e0      : 196.1.95.130/26   passerelle 196.1.95.129
- PC4 e0      : 196.1.95.190/26   passerelle 196.1.95.129

LAN DGO (196.1.95.192/27)
- R-DGO f0/0  : 196.1.95.193/27
- PC5 e0      : 196.1.95.194/27   passerelle 196.1.95.193
- PC6 e0      : 196.1.95.222/27   passerelle 196.1.95.193

WAN DSTI - DGAE (196.1.95.224/30)
- R-DSTI s2/0 : 196.1.95.225/30
- R-DGAE s2/0 : 196.1.95.226/30

WAN DGAE - DGO (196.1.95.228/30)
- R-DGAE s2/1 : 196.1.95.229/30
- R-DGO s2/1  : 196.1.95.230/30

WAN DSTI - DGO (196.1.95.232/30)
- R-DSTI s2/1 : 196.1.95.233/30
- R-DGO s2/0  : 196.1.95.234/30


5. CONFIGURATION DES ROUTEURS


Corrections apportees par rapport a l'enonce initial :
- 196.1.95.266 remplace par 196.1.95.226 sur R-DSTI
- 192.1.95.234 remplace par 196.1.95.234 sur R-DSTI

5.1 Routeur R-DSTI

hostname R-DSTI
no ip domain-lookup

interface FastEthernet0/0
 description LAN_DSTI
 ip address 196.1.95.1 255.255.255.128
 no shutdown

interface Serial2/0
 description WAN_DSTI_DGAE
 ip address 196.1.95.225 255.255.255.252
 clock rate 64000
 no shutdown

interface Serial2/1
 description WAN_DSTI_DGO
 ip address 196.1.95.233 255.255.255.252
 no shutdown

ip route 196.1.95.128 255.255.255.192 196.1.95.226
ip route 196.1.95.228 255.255.255.252 196.1.95.234
ip route 196.1.95.192 255.255.255.224 196.1.95.234

5.2 Routeur R-DGAE

hostname R-DGAE
no ip domain-lookup

interface FastEthernet0/0
 description LAN_DGAE
 ip address 196.1.95.129 255.255.255.192
 no shutdown

interface Serial2/0
 description WAN_DGAE_DSTI
 ip address 196.1.95.226 255.255.255.252
 no shutdown

interface Serial2/1
 description WAN_DGAE_DGO
 ip address 196.1.95.229 255.255.255.252
 clock rate 64000
 no shutdown

ip route 196.1.95.0 255.255.255.128 196.1.95.225
ip route 196.1.95.192 255.255.255.224 196.1.95.230
ip route 196.1.95.232 255.255.255.252 196.1.95.225

5.3 Routeur R-DGO

hostname R-DGO
no ip domain-lookup

interface FastEthernet0/0
 description LAN_DGO
 ip address 196.1.95.193 255.255.255.224
 no shutdown

interface Serial2/0
 description WAN_DGO_DSTI
 ip address 196.1.95.234 255.255.255.252
 no shutdown

interface Serial2/1
 description WAN_DGO_DGAE
 ip address 196.1.95.230 255.255.255.252
 no shutdown

ip route 196.1.95.0 255.255.255.128 196.1.95.233
ip route 196.1.95.128 255.255.255.192 196.1.95.229


6. TESTS ET VALIDATIONS


6.1 Ping depuis PC1 (196.1.95.2)

Vers PC3 (196.1.95.130 - LAN DGAE) :
- Premier paquet en timeout (resolution ARP)
- Paquets suivants OK avec TTL 62
- Deux sauts traverses : R-DSTI puis R-DGAE

Vers PC5 (196.1.95.194 - LAN DGO) :
- Premier paquet en timeout
- Paquets suivants OK avec TTL 61
- Connectivite inter-LAN validee

6.2 Tables de routage (show ip route)

R-DSTI :
- Reseaux connectes C : 196.1.95.0/25, 196.1.95.224/30, 196.1.95.232/30
- Routes statiques S   : 196.1.95.128/26 via 196.1.95.226, 196.1.95.192/27 via 196.1.95.234, 196.1.95.228/30 via 196.1.95.234

R-DGAE :
- Reseaux connectes C : 196.1.95.128/26, 196.1.95.224/30, 196.1.95.228/30
- Routes statiques S   : 196.1.95.0/25 via 196.1.95.225, 196.1.95.192/27 via 196.1.95.230, 196.1.95.232/30 via 196.1.95.225

R-DGO :
- Reseaux connectes C : 196.1.95.192/27, 196.1.95.228/30, 196.1.95.232/30
- Routes statiques S   : 196.1.95.0/25 via 196.1.95.233, 196.1.95.128/26 via 196.1.95.229

Toutes les routes statiques affichent la metrique 1/0 (distance administrative 1, metrique 0).

6.3 Analyse Wireshark

Capture WAN (R-DSTI Serial2/0 vers R-DGAE Serial2/0) :
- Trafic de fond : SLARP (keepalive HDLC) et CDP (decouverte Cisco)
- Filtre icmp : Echo Request 196.1.95.2 vers 196.1.95.130 et Echo Reply inverse
- Encapsulation : Cisco HDLC puis IPv4 puis ICMP
- Taille : 88 octets
- TTL observe : 63 (un routeur deja traverse depuis PC1)
- Aucune trame ARP ni adresse MAC sur liaison serie point a point

Capture LAN (PC1 Ethernet0 vers Switch1 Ethernet1) :
- Resolution ARP : Who has 196.1.95.1 Tell 196.1.95.2
- ARP Reply : 196.1.95.1 is at c4 01 57 ac 00 00
- Echo Request TTL 64 emis par PC1
- Echo Reply TTL 62 (decrement de 2 par R-DGAE et R-DSTI)
- Encapsulation : Ethernet II puis IPv4 puis ICMP
- Taille : 98 octets
- Trafic de fond CDP dans IEEE 802.3 et LLC


7. REPONSES AUX QUESTIONS THEORIQUES


7.1 Types de routage statique

1. Route statique de reseau : route vers un sous-reseau precis avec masque.
2. Route par defaut : 0.0.0.0/0, route de dernier recours pour reseaux stub.
3. Route d'hote : masque /32 (255.255.255.255) pour une seule machine.
4. Route flottante : route de secours avec distance administrative superieure.
5. Route recapitulative ou agregee : regroupe plusieurs sous-reseaux contigus.
6. Selon le saut suivant : interface de sortie, adresse next-hop ou les deux.

7.2 Cas d'utilisation du routage statique

- Petits reseaux ou topologies simples avec peu de routeurs.
- Reseaux en cul-de-sac (stub networks) avec un seul point de sortie.
- Liaisons de secours en complement d'un protocole dynamique.
- Reseaux exigeant un controle strict et previsible du chemin.
- Liaisons WAN a faible debit pour eviter les mises a jour periodiques.

7.3 Avantages

- Simplicite de configuration et de comprehension.
- Aucune bande passante consommee par du trafic de routage.
- Aucune charge CPU ou RAM sur les routeurs.
- Controle total et securite du chemin emprunte.
- Depannage simple car table de routage previsible.

7.4 Inconvenients

- Passage a l'echelle difficile et risque d'erreurs humaines.
- Pas d'adaptation automatique en cas de panne de lien.
- Maintenance lourde a chaque modification de topologie.
- Pas de decouverte automatique des voisins ni de calcul du meilleur chemin.




9. CONCLUSION


Ce TP a permis de deployer un routage statique complet entre trois sites distants relies par des liaisons series HDLC.
Les tests de ping inter-LAN, les tables de routage avec routes connectees et statiques, ainsi que les captures Wireshark ARP, ICMP, SLARP et CDP valident le bon fonctionnement du plan d'adressage VLSM et du routage statique.


