# Situation 1
## identification du problème :
l'utilisateur n'arrive pas a accéder au page www.google.com ni a www.woodytoys.lab il doit écrire lui meme l'adresse ip du site qu'il cherche.

## Collecte des symptômes : 

* quand je **ping www.google.com** on vois 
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

allons voir dans sont fichier de conf avec cat :

![image](https://github.com/user-attachments/assets/4179b495-c83a-4b06-9f08-adc3351cc02d)

on vois que le allow-recursion a comme adresse du réseau 192.168.1.0/24 alors que l'adresse du réseau est 192.168.0.0/24

## Proposition de solution :

utiliser nano pour modifier l'erreur dans le named.conf ajouter le forward: only & mettre la bonne adresse dans le allow-recursion puis relancer le service avec **service named reload**

# Situation 2
## identification du problème :
www.woodytoys.lab n'est pas accessible en gros l'utilisateur ne peux pas accéder le réseau intern 

## Collecte des symptômes : 

ont lance wireshark sur l'interface client

si ont fait un dig www.woodytoys.lab toujour sur le client on vois se si
![image](https://github.com/user-attachments/assets/13789d2f-58ec-4407-a890-bf2e8e59ca2b)
et sur wireshark
![Capture d’écran du 2024-11-26 16-18-55](https://github.com/user-attachments/assets/0230d749-7018-440a-b075-25b578f8d9c2)
on vois No such name A www.woodytoys.lab SOA il y a donc possiblement un probleme dans le soa 

## Description du problème :
l'erreur est dans le soa ont a oublie d'ajouter le réseau 192.168.0.0/24 et dans le resolver il manque les forward : only

## Proposition de solution :
modifier les fichiers de named.conf de soa et du résolver

# Situation 3
## identification du problème :
## Collecte des symptômes : 
## Description du problème :
## Proposition de solution :