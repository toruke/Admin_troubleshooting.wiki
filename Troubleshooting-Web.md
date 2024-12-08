_**Arens/benjamin/12.24/2TM1**_

_**Dierickx/simon/12.24/2TL2**_

* [Situation 1](https://github.com/toruke/Admin_troubleshooting/wiki/Troubleshooting-Web#situation-1-)
* [Situation 2](https://github.com/toruke/Admin_troubleshooting/wiki/Troubleshooting-Web#situation-2-)

# Situation 1 : 

## Identification du problème :

* On utilise links sur le client. La commande lancée est links http://www.woodytoys.lab, et on arrive bien sur la page "www":

![image](https://github.com/user-attachments/assets/aa3fe1f9-4358-4dbc-9983-ff73c514feca)
![image](https://github.com/user-attachments/assets/af49ff37-3f9b-4bd6-bc5d-306ad88cd792)

* Par contre, la page "blog" ne semble pas accessible ou n'existe pas lorsque l'on tape la commande http://blog.woodytoys.lab.

![image](https://github.com/user-attachments/assets/7673c385-5bc8-48b0-947d-41f63d41ddfc)
![image](https://github.com/user-attachments/assets/2b922c7e-15c6-40fd-8bf8-bc19bec292e7)

Il semble y avoir un problème pour accéder à la page "blog".

## Collecte des symptômes :

* Utilisons Wireshark pour vérifier si tout va bien lorsque l'on essaie d'accéder à la page (lancer depuis le client).

![image](https://github.com/user-attachments/assets/172a8715-7520-49db-a57c-ad0f8b577a1b)

Wireshark montre que le comportement du SOA semble correct.

* On remarque une anomalie ici : on envoie bien une requête GET pour obtenir la page "blog", mais le serveur nous renvoie la page "www".

![image](https://github.com/user-attachments/assets/2b9cb9f8-9692-4ab4-a620-c3e10f4903d6)

* Utilison la commande netstat -lntp pour voir ce qui est ouvert sur la machine.

![image](https://github.com/user-attachments/assets/57870455-fc90-4c2d-a6ca-d8c1cb1ef943)

Essayons d'accéder au site via le port 8000.

![image](https://github.com/user-attachments/assets/d9c4adf8-cd17-4818-a499-786aaea62457)
![image](https://github.com/user-attachments/assets/88b460f4-5bd5-423d-a22d-dee7dd6ec44d)

On voit qu'on arrive à accéder au site. J'imagine que le problème vient d'une mauvaise configuration du port, ce qui empêche d'accéder au site "blog" sans préciser le port. allons regarder sa config 

* En utilisant la commande apache2ctl -S pour vérifier les VirtualHosts configurés.

![image](https://github.com/user-attachments/assets/4c2a6fa6-a591-4077-ba62-8129947e07da)

## Description du problème :

On voit que les pages sont accessibles, mais uniquement sur des ports spécifiques : le port 80 nous donne la page "www", et le port 8000 nous donne la page "blog".

![image](https://github.com/user-attachments/assets/478a63e4-0095-46d6-b974-d40b8dd28ea4)
![image](https://github.com/user-attachments/assets/5a2f26b7-8ffa-4b29-b6be-198f38641333)

L'erreur provient du fichier de configuration blog-woodytoys-lab.conf.

![image](https://github.com/user-attachments/assets/b1ff607c-2d14-483a-b7b7-3956ad0aaf1e)

## Proposition de solution :

Changeons le port dans le fichier blog-woodytoys-lab.conf et relançons le serveur avec la commande service apache2 reload.

![image](https://github.com/user-attachments/assets/6240a133-c4b1-4e3f-bda3-6c8a5fa96a28)
![image](https://github.com/user-attachments/assets/e3e36cc7-52f5-4efe-818d-a24a13278be9)



# Situation 2 : 

## Identification du problème :

* Vérifions si le problème est présent sur le site www.woodytoys.lab avec links sur le poste client.

![image](https://github.com/user-attachments/assets/89fcade8-ab9a-43bc-a778-68dbc23e6375)

On voit bien qu'il y a un problème sur le site www. On obtient une erreur 404, qui signifie que la ressource demandée, généralement une page web, n'a pas été trouvée.

## Collecte des symptômes :

* Utilisons la commande dig, qui nous permet d'interroger les serveurs DNS et d'obtenir des informations utiles pour le diagnostic.

![image](https://github.com/user-attachments/assets/feafa64b-4fb9-456d-9592-f947e7db108d)

On voit qu'il n'y a pas de problème au niveau du SOA et du resolver.

* Regardons ce qu'il se passe au niveau de Wireshark sur le client directeur.

![image](https://github.com/user-attachments/assets/47cf0589-4ddf-450c-9ddc-8b43d21eb333)

On voit que la page n'est pas trouvée, il y a donc bien une erreur au niveau du serveur www.

* Regardons si tous les ports sont bien ouverts et si tout le monde peut accéder au serveur grâce à la commande netstat -lntp.

![image](https://github.com/user-attachments/assets/e9d33c5d-d85e-489e-a028-1ff5ba1bb47d)

Aucune anomalie réelle ici.

* Utilisons la commande apache2ctl -S pour vérifier les VirtualHosts configurés.

![image](https://github.com/user-attachments/assets/7ed9c482-ee5b-4339-8b37-45abff272389)
 
On ne voit rien de très concluant.

* Regardons si tout va bien dans le fichier de configuration de www.

![image](https://github.com/user-attachments/assets/07bc28e4-b22f-4262-9d23-8edea4a44827)

Ici, sur la ligne DirectoryIndex home.html, il cherche home.html, mais le problème est que le fichier n'existe pas, ce qui entraîne une erreur 404.

## Description du problème :

L'erreur vient donc du fichier de configuration, où le serveur cherche une page HTML qui n'existe pas, ce qui entraîne l'erreur 404 sur links.

## Proposition de solution :

Modifions le fichier www-woodytoys.lab.conf en supprimant la ligne DirectoryIndex home.html pour la remplacer par DirectoryIndex index.html, ou en supprimant carrément cette ligne.

Puis, relançons le serveur Apache.

![image](https://github.com/user-attachments/assets/1962ba0e-fc9f-40a3-b488-ead7547c76f3)
![image](https://github.com/user-attachments/assets/f63bce8a-b134-47e0-b876-93b761ffe2ba)