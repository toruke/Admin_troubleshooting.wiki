# Situation 1
## identification du problème :
> l'utilisateur n'arrive pas a accéder au page www.google.com ni a www.woodytoys.lab il doit écrire lui meme l'adresse ip du site qu'il cherche.

## Collecte des symptômes : 
>* on regarde si on a une adresse ip avec ifconfig ou ip addr puis on va ping 8.8.8.8 pour le moment tout fonctionne 
>* on va donc activer wireshark sur le pc du client pour voir si le dora est correct on va utiliser dhclient -r pour supprimer notre adresse et on va redemander avec dhclient on vois le dora s'effectuer 
![image](https://github.com/user-attachments/assets/70786a08-fb86-49b2-9dbd-113dc5c44b53)
