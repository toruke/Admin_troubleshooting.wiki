# STUN (Session Traversal Utilities for NAT)

Le protocole **STUN** permet aux applications d'obtenir des informations sur leur environnement réseau, notamment leur adresse IP publique et le type de NAT utilisé. STUN est essentiel pour les communications en temps réel, comme la VoIP et WebRTC, qui nécessitent des connexions directes entre pairs.

## Introduction

STUN est défini dans la [RFC 5389](https://tools.ietf.org/html/rfc5389). Il est conçu pour résoudre les problèmes liés à l'utilisation du NAT (Network Address Translation), qui complique l'établissement de connexions directes en modifiant les adresses IP et les ports des paquets réseau.

## Objectifs

STUN a deux objectifs principaux :

1. Permettre à un client derrière un NAT ou un pare-feu de découvrir son adresse IP publique.
2. Identifier le type de NAT (Full Cone, Restricted Cone, Symmetric, etc.) afin de déterminer si une communication directe est possible.

## Fonctionnement
STUN fonctionne selon les étapes suivantes :

![image](https://github.com/user-attachments/assets/9dacde7a-e9ab-47f2-844f-a39a32db4087)

1. Le point de terminaison, dans ce cas un téléphone IP utilisant le protocole SIP avec l'adresse IP privée 192.168.1.25, envoie une requête STUN via le routeur (192.168.1.254) au serveur STUN (66.185.18.43) en utilisant le port source 5060.

2. Le routeur (192.168.1.254) retransmet la requête au serveur STUN (66.185.18.43) et change le port de 5060 à 14060.

3. Le serveur STUN (66.185.18.43) répond au point de terminaison en envoyant les informations à l'adresse IP externe 66.185.18.42 du routeur, spécifiant que la demande a été reçue de l'adresse IP publique et du port 14060 du routeur.


## Protocoles et ports

- **Protocoles pris en charge** : STUN fonctionne principalement avec **UDP**, mais peut également utiliser **TCP**.
- **Port par défaut** : 3478 (UDP/TCP)

## Limites

Bien que STUN soit très utile, il présente certaines limites :

- Il est inefficace avec des NAT très restrictifs ou asymétriques.
- Il ne contourne pas les pare-feux qui bloquent le trafic entrant.
- Pour les scénarios complexes, **TURN** (Traversal Using Relays around NAT) est souvent nécessaire.

## Cas d'utilisation

- **VoIP** : Communication vocale sur IP (exemple : Skype, SIP).
- **WebRTC** : Communication en temps réel dans les navigateurs.
- **Jeux en ligne** : Facilitation des connexions directes entre joueurs.

## Trace STUN
![Capture d'écran 2024-12-28 143507](https://github.com/user-attachments/assets/64a90c82-2fe3-4a09-ba7e-f6f42dd1a25c)

![image](https://github.com/user-attachments/assets/976dc0bf-601a-4c2a-a2f2-3a8f25e38182)

Cette capture montre un exemple classique d'utilisation combinée de STUN et TURN :

* STUN est utilisé pour découvrir l'adresse IP publique et les ports externes.
* TURN est utilisé pour relayer les données lorsque le NAT empêche une connexion directe.

## Bibliographie

- [RFC 5389 - STUN](https://tools.ietf.org/html/rfc5389)  
- [TURN et STUN : Différences et complémentarités](https://en.wikipedia.org/wiki/STUN)
- [Chat de création de l'article Chatgpt](https://chatgpt.com/share/676ff960-d000-8012-9ce6-12e64f01de0e)
- [Clearlyip image et explication du fonctionnement](https://clearlyip.com/2021/12/07/the-stun-protocol/)

---

- STUN est souvent utilisé en combinaison avec d'autres protocoles comme **ICE** (Interactive Connectivity Establishment) pour maximiser la connectivité.
- Les développeurs peuvent implémenter STUN à l'aide de bibliothèques open source telles que [pjsip](https://www.pjsip.org/) ou [libnice](https://libnice.freedesktop.org/).

## explication de l'utilisation de l'ia :
Ici, j'ai utilisé ChatGPT pour créer le texte. Je lui ai donné un cadre et je lui ai demandé de me fournir les informations sur lesquelles il se base. Ensuite, j'ai modifié certaines parties qui me paraissaient incompréhensibles ou mal expliquées grâce à des sites web où j'ai pu trouver des illustrations et des exemples parlants. Je lui ai donné des images d'une trace sur le protocole étudié et je lui ai demandé de m'expliquer ce qui se passait.