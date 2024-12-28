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

1. **Requête au serveur STUN**  
   Le client envoie une requête STUN à un serveur STUN situé sur Internet.
   
2. **Réponse du serveur STUN**  
   Le serveur répond en fournissant l'adresse IP publique et le port externe utilisés par le client.

3. **Identification du type de NAT**  
   STUN aide également à comprendre la manière dont le NAT traite les connexions, ce qui est crucial pour établir des communications pair-à-pair.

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

## Bibliographie

- [RFC 5389 - STUN](https://tools.ietf.org/html/rfc5389)  
- [TURN et STUN : Différences et complémentarités](https://en.wikipedia.org/wiki/STUN)
- [Chat de création de l'article Chatgpt](https://chatgpt.com/share/676ff960-d000-8012-9ce6-12e64f01de0e)
- [Clearlyip image et explication du fonctionnement](https://clearlyip.com/2021/12/07/the-stun-protocol/)

---
### image
![image](https://github.com/user-attachments/assets/976dc0bf-601a-4c2a-a2f2-3a8f25e38182)
![image](https://github.com/user-attachments/assets/1f2f1cbf-231b-489d-830e-e38efb2a0b60)
![image](https://github.com/user-attachments/assets/1a847944-9d5c-4581-ab6d-5def3c3231ce)
![Stun Protocol](https://github.com/user-attachments/assets/9ee32b29-1923-4ad6-803a-ccf00cf4534b)
![stun_voip1](https://github.com/user-attachments/assets/3dc0c3f2-f101-4a20-b3b9-a3f915c630ca)
### Notes


- STUN est souvent utilisé en combinaison avec d'autres protocoles comme **ICE** (Interactive Connectivity Establishment) pour maximiser la connectivité.
- Les développeurs peuvent implémenter STUN à l'aide de bibliothèques open source telles que [pjsip](https://www.pjsip.org/) ou [libnice](https://libnice.freedesktop.org/).
