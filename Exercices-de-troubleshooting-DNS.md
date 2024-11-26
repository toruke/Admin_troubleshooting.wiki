# Situation 1
## identification du problème :
> l'utilisateur n'arrive pas a accéder au page www.google.com ni a www.woodytoys.lab il doit écrire lui meme l'adresse ip du site qu'il cherche.

## Collecte des symptômes : 

### se qui fonctionne:

>* on regarde si on a une adresse ip avec **ifconfig** ou **ip addr** puis on va **ping 8.8.8.8** pour le moment tout fonctionne 

>* on va donc activer **wireshark** sur l'interface du pc du client pour voir si le dora est correct on va utiliser **dhclient -r** pour supprimer notre adresse et on va redemander avec **dhclient** on vois le dora s'effectuer 
![image](https://github.com/user-attachments/assets/1b9a58ea-a7ea-4b7e-aa75-b6fca8bd9bc7)
on va donc observer la partie ack se que le serveur va nous revoyer
![image](https://github.com/user-attachments/assets/d31ec7ce-f505-4d52-ba2e-691797ec49a0)
on vois que le dhcp a bien donné sont adresse 192.168.0.1, le masque de sous réseau /24 , la default-gateway 192.168.0.254, le nom de domain woodytoys.lab, et l'adresse du resolver 192.168.0.2

### vrai symptome:

>* quand je **ping www.google.com** on vois 
![image](https://github.com/user-attachments/assets/34933be0-2b08-4b80-8daf-b81e98003c0d)
maintenant allons voir du coté de **wireshark** les requetes dns:

![image](https://github.com/user-attachments/assets/73a6ea3a-28c7-47eb-ab1c-510e266e14a3)
![image](https://github.com/user-attachments/assets/e876110b-fb26-4dc8-bc2e-93d33879768c)


on vois dans les infos que la query a été refuser on peux donc dire que le resolver rejet la requetes du client probleme dans le named.conf du client



## Description du problème :

allons voir dans sont fichier de conf avec cat :

![image](https://github.com/user-attachments/assets/4179b495-c83a-4b06-9f08-adc3351cc02d)

on vois que le allow-recursion a comme adresse du réseau 192.168.1.0/24 alors que l'adresse du réseau est 192.168.0.0/24

## Proposition de solution :

utiliser nano pour modifier l'erreur dans le named.conf ajouter le forward: only & mettre la bonne adresse dans le allow-recursion puis relancer le service avec **service named reload**