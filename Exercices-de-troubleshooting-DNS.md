# Situation 1
## identification du problème :
l'utilisateur n'arrive pas a accéder au page www.google.com ni a www.woodytoys.lab il doit écrire lui meme l'adresse ip du site qu'il cherche.

## Collecte des symptômes : 

quand je **ping www.google.com** on vois une erreur 
![image](https://github.com/user-attachments/assets/34933be0-2b08-4b80-8daf-b81e98003c0d)
maintenant allons voir du coté de **wireshark** les requetes dns:

![image](https://github.com/user-attachments/assets/73a6ea3a-28c7-47eb-ab1c-510e266e14a3)
![image](https://github.com/user-attachments/assets/e876110b-fb26-4dc8-bc2e-93d33879768c)

on vois dans les infos que la query a été refuser on peux donc dire que le resolver rejet la requetes du client probleme dans le named.conf du client

quand on **dig www.google.com** sur le client on vois aussi l'erreur de refue de réponse 
![image](https://github.com/user-attachments/assets/31e0ecf7-6e41-4e2f-ae7e-84a4f1e03cd0)


si on utilise le **named-checkconf** sur le resolver il nous montre une erreur 
![image](https://github.com/user-attachments/assets/6f36511d-bd5f-458f-8e2f-dd72e48938e4)
il manque les forward only;



## Description du problème :

allons voir dans sont fichier de conf avec la command cat la ou se trouve l'erreur:

![image](https://github.com/user-attachments/assets/4179b495-c83a-4b06-9f08-adc3351cc02d)

on vois que le allow-recursion a comme adresse du réseau 192.168.1.0/24 alors que l'adresse du réseau est 192.168.0.0/24 il va donc refuser les requetes dns car il vient d'un réseau non autoriser dans sa config

## Proposition de solution :

utiliser nano pour modifier l'erreur dans le named.conf ajouter le forward: only & mettre la bonne adresse dans le allow-recursion puis relancer le service avec **service named reload**

# Situation 2
## identification du problème :
www.woodytoys.lab n'est pas accessible en gros l'utilisateur ne peux pas accéder le réseau intern car il est possible d'accèder a google avec un ping 

## Collecte des symptômes : 

ont lance wireshark sur l'interface client

si ont fait un dig www.woodytoys.lab toujour sur le client on vois se si
![image](https://github.com/user-attachments/assets/13789d2f-58ec-4407-a890-bf2e8e59ca2b)
et sur wireshark
![Capture d’écran du 2024-11-26 16-18-55](https://github.com/user-attachments/assets/0230d749-7018-440a-b075-25b578f8d9c2)
on vois No such name A www.woodytoys.lab SOA il y a donc possiblement un probleme dans le soa ou dans sa zone allons voir sa 

ici j'utilise le ps -A pour voir si le service fonctionne bien

![image](https://github.com/user-attachments/assets/0dd1b0a9-8d80-4ee2-a98d-a552a4ab223d) 

allons voir si le serveur donne accès a sont service sur les bon ports/adresse avec netstat -lntpu

![image](https://github.com/user-attachments/assets/fa178300-8497-40b0-b0ee-63ec45453951)

ici on vois qu'il y a un probleme car l'adresse qui est senser délivrer le service n'est pas bonne il nous donne sont adresse de loopback.



## Description du problème :

on va cat sur le fichier named.conf pour voir 

![image](https://github.com/user-attachments/assets/04ca6a39-24f0-470b-8e34-4f97c23d469b)

on vois que le zone lisen-on il n'y a que l'adresse de la loopback se qui explique le probleme dans le netstat

se qui explique pourquoi le soa ne pouvais pas répondre au resolver car il n'était pas autoriser

## Proposition de solution :

modifier le fichiers du soa nano named.conf et redémarrer le service avec service named  reload (pour etre sur on peux aussi faire un dhclient -r & dhclient meme si je pense que sela n'est pas necessaire dans notre cas)

# Situation 3
## identification du problème :

le client n'arrive pas a accèder au réseau intern mais arrive a accèder a par exemple www.google.com

## Collecte des symptômes : 

on lance wireshark sur l'interface du client
et on va ping www.woodytoys.lab

![image](https://github.com/user-attachments/assets/a6fb8986-4654-4ce6-b818-3b5dd19e3382)

on vois les même erreurs que précédament on va donc revérifier les procéssus lancer sur le serveur avec ps -A

![image](https://github.com/user-attachments/assets/1540fdc4-8887-4582-8350-2c3b3b08ec5c)

on vois que l'adresse est bonne et que le port utiliser est bien le 53 

![image](https://github.com/user-attachments/assets/85904cd0-ebdb-439a-b5a0-9e588c628306)

si on fait un dig sur le resolver on n'a pas une bonne réponse

![image](https://github.com/user-attachments/assets/ca781f77-9356-4d80-a0bc-0ea87e7ff645)

si on fait un dig sur le soa on vois une bonne réponse du serveur

![image](https://github.com/user-attachments/assets/1bafb14c-98c9-4040-ae03-28d132be5893)


## Description du problème :

le probleme se trouve sur le resolver on va donc faire un cat sur le named.conf

![image](https://github.com/user-attachments/assets/bcb362b6-561e-4871-af4d-2b2e1de30812)

on vois qu'il manque les zone type : forward dans le fichier named.conf

## Proposition de solution :

ecrire dans le fichier named.conf pour corriger cette erreur et pouvoir utiliser le réseau