# Situation 1
## identification du problème :
> l'utilisateur n'arrive pas a accéder au page www.google.com ni a www.woodytoys.lab il doit écrire lui meme l'adresse ip du site qu'il cherche.

## Collecte des symptômes : 
>* ici on va utiliser : named-checkconf & named-checkzone et cat pour voir l’interrieur des fichiers , wireshark pour voir les packet envoyer 
>* on regarde avec wireshark  l’interface du client qui est connecter au switch et on va ping ici [www.google.com](http://www.google.com/) on peux voir que la requete a été fait sur les A et AAAA et que le retoure a été refuser