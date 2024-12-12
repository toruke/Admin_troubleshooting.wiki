# Analyse de trace Web

## Voici les exigences pour cette analyse web :

1. la trace présente un échange intéressant illustrant le protocole choisi:
2. l'analyse explique les étapes de l'échange identifié:
3. l'analyse explique les rôles respectifs des machines intervenant dans l'échange
4. l'analyse explique les champs d'en-tête du protocole en illustrant sur base de trames provenant de la trace. 
5. l'analyse montre, sur base de la trace, quelle protocole transport est utilisé avec quels numéros de port.  L'étudiant justifie pourquoi le service transport choisi est adéquat pour le service applicatif concerné. 


6. L'étudiant explique les étapes d'un échange HTTP 1.1 (classique), et présente les différents éléments du protocole sur base d'une conversation extraite de la trace.
7. L'étudiant présente également une communication HTTP 2 ou HTTP3 (quic).  Il compare cette trace avec la précédente (HTTP classique), et met en avant les différences rencontrées, à la fois d'un point de vue théorique, et d'un point de vue pratique (sur la trace). 

## Trace Web HTTP 1.1 :

![image](https://github.com/user-attachments/assets/03d94ea7-b539-46ca-8f65-1fadfb0a3cc2)

* Voici une trace web qui va nous montrez comment fonctinne le protocole http ici j'ai contacter la page web `http://forever.com`
sur ma machine à l'ephec j'ai donc l'adresse ip de ma machine `10.4.205.233` et l'adresse du site `146.190.62.39` 

* Les trois premiers packet montre une triple handshake qui inisialise une connexion tcp car http 1.1 utilise specifiquement tcp et rien d'autre 

* On peux voir que le port utiliser est bien le ports 80 du serveur et un port ephemeres du client(packet envoyer depuis le serveur)
![image](https://github.com/user-attachments/assets/3054712d-e638-475a-8765-dd253f3fb0c4)

* On vois aussi que mon pc a envoyer une requetes http on vois apparaitre la méthode GET et la version de http ici 1.1 et l'URI /
![image](https://github.com/user-attachments/assets/61fb8d34-f83c-4872-aa9c-89365b3de26a)
![image](https://github.com/user-attachments/assets/3d02300a-b01f-420e-8c76-89aeaaeb016f)

* Si on regarde se que ma machine a envoyer ont vois ici les champs qui nous donne tout les requetes optionel 

![image](https://github.com/user-attachments/assets/3e8d0f6c-587d-449d-ad9e-05eb717d1459)

* Ici on vois la réponse du serveur a la méthode GET on a donc une réponse 200 OK Succès de la requête
* on vois aussi tout les champs optionel qui vont nous donnée des infos supplémentaire
* on vois le MIME avec la ligne `Content-Type : text/html`
![image](https://github.com/user-attachments/assets/5524b1a4-fc37-4b18-ad98-8616fc5ddf15)

## Trace Web HTTPS
* ici on va voir un probleme pour lire les packets https on va devoir trouve un moyen de les déchiffré:
![image](https://github.com/user-attachments/assets/71e34e6b-30bf-451d-b193-2cd419694ec8)
[https://wiki.wireshark.org/TLS#tls-decryption](TLS decryption)

* le port source du serveur est différent il utilise le port 443 a la place de 80
![image](https://github.com/user-attachments/assets/b189b370-70e6-4201-82e4-a13f5b7f136e)
