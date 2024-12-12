_**Arens/
benjamin/
27.11.24/
2TM1**_

# Situation 1
## identification du problème :

L'utilisateur n'arrive pas à accéder aux pages www.google.com ni www.woodytoys.lab. Il doit entrer manuellement l'adresse IP des sites qu'il souhaite visiter.

1. Quand on effectue un ping [www.google.com](http://www.google.com/), une erreur est affichée :

![image](https://github.com/user-attachments/assets/34933be0-2b08-4b80-8daf-b81e98003c0d)

## Collecte des symptômes : 

1. En analysant les requêtes DNS avec Wireshark sur l'interface client, on remarque que :

![image](https://github.com/user-attachments/assets/73a6ea3a-28c7-47eb-ab1c-510e266e14a3)

![image](https://github.com/user-attachments/assets/e876110b-fb26-4dc8-bc2e-93d33879768c)

Les requêtes DNS sont refusées. Cela indique que le resolver rejette les requêtes du client, probablement à cause d’une erreur dans le fichier named.conf.

2. Un test avec dig [www.google.com](http://www.google.com/) montre également une erreur de recursion:

![image](https://github.com/user-attachments/assets/31e0ecf7-6e41-4e2f-ae7e-84a4f1e03cd0)

3. En exécutant named-checkconf sur le resolver, une erreur est signalée :

![image](https://github.com/user-attachments/assets/6f36511d-bd5f-458f-8e2f-dd72e48938e4)

Il manque l'instruction forward only;.

## Description du problème :

En inspectant le fichier de configuration avec cat, on remarque :

![image](https://github.com/user-attachments/assets/4179b495-c83a-4b06-9f08-adc3351cc02d)

* La directive allow-recursion est configurée avec l’adresse réseau 192.168.1.0/24. Cependant, l’adresse correcte du réseau est 192.168.0.0/24. Cela cause un rejet des requêtes provenant d’un réseau non autorisé. se qui explique les erreurs rencontrer avec la trace wireshark ou le dig 

## Proposition de solution :

1. Modifier le fichier named.conf avec nano pour :

    * Ajouter l’instruction forward only;.
    * Corriger l’adresse dans la directive allow-recursion en utilisant 192.168.0.0/24.

2. Redémarrer le service avec : service named reload

# Situation 2

## identification du problème :

L'utilisateur ne peut pas accéder au site www.woodytoys.lab sur le réseau interne, mais il peut accéder à des sites comme Google.

## Collecte des symptômes : 

1. Analyse avec Wireshark :
Si l'on exécute un dig [www.woodytoys.lab](http://www.woodytoys.lab/), on observe :

![Capture d’écran du 2024-11-26 16-18-55](https://github.com/user-attachments/assets/0230d749-7018-440a-b075-25b578f8d9c2)

* La réponse contient : No such name A [www.woodytoys.lab](http://www.woodytoys.lab/) SOA.
* Cela suggère un problème dans la configuration de la zone ou du SOA.

2. Vérification des processus actifs avec ps -A :

![image](https://github.com/user-attachments/assets/0dd1b0a9-8d80-4ee2-a98d-a552a4ab223d) 

3. Vérification des ports avec netstat -lntpu :

![image](https://github.com/user-attachments/assets/fa178300-8497-40b0-b0ee-63ec45453951)

le port 53 est bien utiliser mais
L’adresse configurée est celle de la boucle locale (127.0.0.1) au lieu de l’adresse réseau publique.



## Description du problème :

En inspectant le fichier named.conf, on trouve :

![image](https://github.com/user-attachments/assets/04ca6a39-24f0-470b-8e34-4f97c23d469b)

* La directive listen-on est configurée uniquement pour l’adresse de la boucle locale, ce qui empêche les clients sur le réseau interne d’accéder au service DNS.

## Proposition de solution :
1. Modifier le fichier named.conf pour inclure l'adresse réseau correcte dans la directive listen-on.

2. Redémarrer le service avec : service named reload

# Situation 3

## identification du problème :

Le client ne parvient pas à accéder au réseau interne mais peut accéder à des sites externes comme Google.

## Collecte des symptômes : 
1. Wireshark montre des erreurs similaires à celles des situations précédentes.

![image](https://github.com/user-attachments/assets/a6fb8986-4654-4ce6-b818-3b5dd19e3382)

2. on va vérifier que le service fonctionne bien sur le soa:

![Capture d’écran du 2024-11-27 02-42-42](https://github.com/user-attachments/assets/08326d64-b5c8-415f-8c06-960d7d4f6e1a)

3. vérifion que les ports et les adresses sont bonne avec la command netstat -lntpu

![image](https://github.com/user-attachments/assets/23fa1087-ba1d-49f3-96ee-7ddb22ff990c)

on vois qu'il n'y a rien sur le soa allons voir sur le resolver .

4. dig sur le resolver renvoie une réponse incorrecte :

![image](https://github.com/user-attachments/assets/ca781f77-9356-4d80-a0bc-0ea87e7ff645)

Alors que dig sur le SOA montre une réponse correcte :

![image](https://github.com/user-attachments/assets/1bafb14c-98c9-4040-ae03-28d132be5893)
 
on vois que le probleme viens bien du resolver 

## Description du problème :

En inspectant le fichier named.conf du resolver:

![image](https://github.com/user-attachments/assets/bcb362b6-561e-4871-af4d-2b2e1de30812)

La configuration de la zone manque l’instruction type forward;.

## Proposition de solution :

1. Ajouter les instructions manquantes dans le fichier named.conf pour configurer correctement les zones de type forward.

2. Redémarrer le service : service named reload