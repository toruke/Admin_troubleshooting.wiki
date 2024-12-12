# Analyse de trace Web

## Exigences pour cette Analyse Web :

1. la trace présente un échange intéressant illustrant le protocole choisi:
2. l'analyse explique les étapes de l'échange identifié:
3. l'analyse explique les rôles respectifs des machines intervenant dans l'échange
4. l'analyse explique les champs d'en-tête du protocole en illustrant sur base de trames provenant de la trace. 
5. l'analyse montre, sur base de la trace, quelle protocole transport est utilisé avec quels numéros de port.  L'étudiant justifie pourquoi le service transport choisi est adéquat pour le service applicatif concerné. 
6. L'étudiant explique les étapes d'un échange HTTP 1.1 (classique), et présente les différents éléments du protocole sur base d'une conversation extraite de la trace.
7. L'étudiant présente également une communication HTTP 2 ou HTTP3 (quic).  Il compare cette trace avec la précédente (HTTP classique), et met en avant les différences rencontrées, à la fois d'un point de vue théorique, et d'un point de vue pratique (sur la trace). 

## Trace Web HTTP 1.1 :
1. Voici une trace web qui illustre le fonctionnement du protocole HTTP. Dans cet exemple, j'ai contacté la page web `http://forever.com` depuis ma machine à l'EPHEC, dont l'adresse IP est `10.4.205.233`. L'adresse IP du serveur est `146.190.62.39`.

![image](https://github.com/user-attachments/assets/03d94ea7-b539-46ca-8f65-1fadfb0a3cc2)

2. Triple Handshake TCP :

* Les trois premiers paquets montrent un triple handshake qui initialise une connexion TCP, car HTTP 1.1 utilise spécifiquement TCP.
* On peut voir que le port utilisé est le port 80 du serveur et un port éphémère du client.

![image](https://github.com/user-attachments/assets/3054712d-e638-475a-8765-dd253f3fb0c4)
3. Requête HTTP GET :
* Mon PC a envoyé une requête HTTP. On peut voir apparaître la méthode `GET`, la version HTTP utilisée (`1.1`), et l’URI `/`.
![image](https://github.com/user-attachments/assets/61fb8d34-f83c-4872-aa9c-89365b3de26a)
![image](https://github.com/user-attachments/assets/3d02300a-b01f-420e-8c76-89aeaaeb016f)

4. Champs d’en-tête de la requête :
* La requête contient plusieurs champs optionnels qui fournissent des informations supplémentaires sur le client.
![image](https://github.com/user-attachments/assets/3e8d0f6c-587d-449d-ad9e-05eb717d1459)
* on a déjà vue la premiere la ligne de requête
* `Host: httpforever.com` c'est le nom de domain ciblé par la requête.
* `User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:128.0) Gecko/20100101 Firefox/128.0` donne des information sur le client exemple ici il a vue que j'était sur firefox et linux la version du navigateur etc ...
* `Accept: text/html, application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/png,image/svg+xml,*/*;q=0.8` spécifie les types MIME acceptés pour la réponse :

* `Accept-Language: fr,fr-FR;q=0.8,en-US;q=0.5,en;q=0.3` Langues préféres pour la réponse : 
* `Accept-Encoding: gzip, deflate` Méthodes de compression acceptées.
* `Connection: keep-alive` Demande au serveur de garder la connexion TCP ouverte pour une réutilisation dans les requêtes suivantes.
* `Upgrade-Insecure-Requests: 1` Indique que le client préfère que le serveur redirige automatiquement les requêtes HTTP non sécurisées (HTTP) vers HTTPS si possible.
* `Sec-GPC: 1` Global Privacy Control (GPC) : Indique que l’utilisateur souhaite limiter le partage de ses données personnelles conformément aux réglementations de confidentialité (comme le RGPD ou la CCPA).
* `Priority: u=0, i` Priorité HTTP/2 ou HTTP/3 (peut être transmis même dans HTTP/1.1 par compatibilité ascendante) :

5. Réponse du serveur :
* Le serveur répond avec un code `200 OK`, indiquant le succès de la requête.
* Les champs d’en-tête de la réponse incluent des informations comme le type de contenu (MIME), ici `Content-Type: text/html`.

![image](https://github.com/user-attachments/assets/5524b1a4-fc37-4b18-ad98-8616fc5ddf15)

## Trace Web HTTPS:
1. Connexion HTTPS :
* J'ai capturé une trace HTTPS en me connectant à Moodle (137.74.73.10) depuis ma machine (10.4.205.233).
* Contrairement à HTTP 1.1, on remarque plusieurs requêtes dans un seul paquet, grâce à l’optimisation apportée par HTTP/2.

![image](https://github.com/user-attachments/assets/b69a717e-3f22-4c24-8966-910c38f58b83)
2. Utilisation du Port 443 :
* HTTPS utilise le port 443 au lieu du port 80, réservé à HTTP non sécurisé.
![image](https://github.com/user-attachments/assets/a7dc197a-c34f-4cad-a545-a08f02a98f4c)

3. Multiplexage:
* HTTP/2 permet le multiplexage, c'est-à-dire la gestion de plusieurs requêtes en parallèle sans contrainte. Cela est visible dans la trace.

![image](https://github.com/user-attachments/assets/a6cc53c7-15f5-412b-9d42-9679424a032b)

* En analysant plus précisément les paquets, on peut observer les détails des différentes requêtes.
![image](https://github.com/user-attachments/assets/69e03525-16c8-4e86-abff-cceae8c8da99)

## déchiffrage de HTTPS sur Firefox: 

1. Problème HTTPS :

* Lors de la lecture de paquets HTTPS, les données sont chiffrées. Pour analyser ces paquets, il est nécessaire de les déchiffrer.
![image](https://github.com/user-attachments/assets/71e34e6b-30bf-451d-b193-2cd419694ec8)
2. Solution avec SSLKEYLOGFILE :

* J'ai demandé de l’aide à ChatGPT et j’ai configuré une variable d'environnement pour exporter les clés TLS.
* Commande utilisée : `export SSLKEYLOGFILE=/home/<votre-utilisateur>/sslkeys.log`
* Ensuite, j’ai configuré Wireshark pour utiliser ce fichier en allant dans Edit > Preferences > Protocols > TLS, et en renseignant le chemin vers le fichier sslkeys.log.
3. Résultat :
* Après avoir relancé Firefox-ESR avec cette configuration, les paquets HTTPS sont désormais déchiffrés.
