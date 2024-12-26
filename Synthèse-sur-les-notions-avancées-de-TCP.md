# TCP les mécanismes mis en oeuvre pour garantir la fiabilité de la transmission :

Ces mécanismes incluent les numéros de séquence, les messages d'accusé de réception, les délais d'attente et le fenêtrage.

* le mécanismes de gestion des erreurs est géré par le concept de numéros de séquence. quand les données sont reçues par le destinataire, TCP va utilisé le numéros de séquence pour réassembler les données dans le bon ordre. Si des segments sont manquants ou reçus dans le désorde, TCP peut demander la retransmission des segments manquants en fonction des numéros de séquence 

![image](https://github.com/user-attachments/assets/1193f625-26e9-430f-82b5-b4dfb234ae38)

Le numéro de séquence relatif est positionné à 0 pour faciliter la lecture et la compréhension lorsqu'un humain analyse la capture de paquets. En réalité, chaque hôte s'appuie sur un ISN, pour Initial Sequence Number, en français numéro de séquence initial, comme première valeur pour le numéro de séquence.

![image](https://github.com/user-attachments/assets/7f6aa3e7-01b2-4cdb-919e-a8f827891db1)

* Les messages d'accusé de réception (ACK) on aussi un rôle important dans la gestion des erreurs TCP. Lorsqu'un appareil reçoit des données, il renvoie un message d'accusé de réception (ACK) à l'expéditeur pour confirmer la réception des données.Si l'expéditeur ne reçoit pas d'ACK dans un certain délai, il suppose que les données ont été perdues ou corrompues pendant la transmission et lance la retransmission des données.

![image](https://github.com/user-attachments/assets/10a35e00-cb5d-41fa-b19e-2cebfbeffd9e)

* Les délais d'attente sont un autre mécanisme important de gestion des erreurs dans TCP. TCP utilise des minuteries pour suivre le temps aller-retour entre l'envoi d'un segment et la réception d'un accusé de réception. Si l'expéditeur ne reçoit pas d'accusé de réception dans le délai prévu, il retransmet les données pour garantir une livraison fiable. La valeur du délai d'attente est ajustée dynamiquement en fonction des conditions du réseau pour optimiser les performances et la fiabilité.

![image](https://github.com/user-attachments/assets/181b9705-e328-4b8d-9626-8b10cc6b886e)

* Le fenêtrage est un mécanisme de contrôle de flux dans TCP qui permet de gérer la quantité de données envoyées entre l'expéditeur et le destinataire. TCP utilise une fenêtre glissante pour contrôler le flux de données, permettant à l'expéditeur de transmettre plusieurs segments avant de recevoir un accusé de réception. Ce mécanisme améliore l'efficacité et le débit tout en fournissant également des capacités de récupération d'erreur en permettant à l'expéditeur de retransmettre des segments spécifiques si nécessaire.

![image](https://github.com/user-attachments/assets/2dfa9895-d2e6-4647-badb-32615dd94ab5)
![image](https://cours.zaretti.be/wp-content/uploads/2023/08/sliding.gif)

# Les mécanismes de contrôle de congestion:

La gestion de la fenêtre glissante dans TCP est essentielle pour garantir un transfert de données fiable. Elle repose sur trois phases principales : SlowStart, CongestionAvoidance et FastRecovery, qui permettent de réguler la taille de la fenêtre de transmission en fonction des conditions du réseau pour éviter la congestion.

1. SlowStart :
    Cette phase initiale augmente la taille de la fenêtre de manière exponentielle au début d'une connexion, jusqu'à atteindre un seuil ou détecter une perte de paquet. Cela permet d'explorer rapidement la capacité du réseau tout en limitant les risques de congestion.

2. CongestionAvoidance :
    Une fois le seuil atteint, la croissance de la fenêtre devient additive (augmentation modérée) pour prévenir la saturation du réseau. Cette phase se poursuit jusqu'à la détection d'une perte de paquet.

3. FastRecovery :
    Si une perte est détectée via des accusés de réception en double, la taille de la fenêtre est réduite de façon mesurée (sans retourner en SlowStart). La croissance reprend ensuite de manière additive pour stabiliser rapidement le réseau.

En cas de timeout (perte sévère), TCP réagit plus drastiquement en réduisant considérablement la fenêtre et en revenant à l'état initial de SlowStart, afin de réévaluer prudemment la capacité du réseau.

![image](https://cours.zaretti.be/wp-content/uploads/2023/10/tcp-events.gif)
* SlowStart (en bleu)
* CongestionAvoidance (en vert)
* FastRecovery (en orange)
* Loss (en rouge): Le point d’explosion sur le graphique indique une perte importante de données, causée par un timeout.
# Bibliographie :

* [Etica.org](https://fr.eitca.org/la-cyber-s%C3%A9curit%C3%A9/eitc-est-les-fondamentaux-des-r%C3%A9seaux-informatiques-cnf/protocoles-Internet/comment-TCP-g%C3%A8re-les-erreurs-et-utilise-Windows/examen-examine-comment-TCP-g%C3%A8re-les-erreurs-et-utilise-Windows/quels-m%C3%A9canismes-TCP-utilise-t-il-pour-la-gestion-des-erreurs-lors-de-la-transmission-de-donn%C3%A9es/)
* [TCP congestion](https://perso.univ-lyon1.fr/jean-patrick.gelas/img/tcp.pdf)
* [RFC 793](https://datatracker.ietf.org/doc/html/rfc793.html)
* [It-connect](https://www.it-connect.fr/le-suivi-dune-connexion-tcp-avec-wireshark/)
* [RFC 9293](https://datatracker.ietf.org/doc/html/rfc9293)
* [syllabus admin 1](https://vvandenschrieck.github.io/syllabus-admin-I/2-couche-transport/2.3.%20TCP.html)
* [cours.zaretti.be](https://cours.zaretti.be/courses/networking/bases-des-reseaux/lessons/le-protocole-tcp/)

# utilisation de l'ia :

* J'ai utilisé ChatGPT essentiellement pour corriger des fautes d'orthographe et rendre le texte plus clair sur la congestion.