## Identification du problème :
Le directeur vient de vous appeler, visiblement excédé, car il n'arrive plus ni à consulter ses emails, ni à en envoyer.
Malheureusement, un stagiaire très peu consciencieux a mis les mains dans le service mail, et vous constatez qu'en plus d'avoir, selon ses dires, "optimisé l'email", il a également modifié le mot de passe root sans vous les donner.
Comme le stagiaire en question est en retard ce matin, vous décidez de déjà investiguer le problème sur base des éléments dont vous disposez, à savoir une trace wireshark réalisée sur le lien du poste du directeur

## Collecte des symptômes :
* regardon la trance premiere partie on vois des trames DNS 
![image](https://github.com/user-attachments/assets/9f6bd519-aa23-40bb-b229-04a59214bd7f)
![image](https://github.com/user-attachments/assets/805ddae7-0856-4045-902a-df4c8698bee4)
ici on vois que les RR qui sont A et AAAA respectivement ipv4 et ipv6 et pour A on vois qu'il donne l'adresse du serveur mail.
* regardons les packet IMAP : 
![image](https://github.com/user-attachments/assets/ceb483cf-aae0-4e71-b897-812199dfaf56)
![image](https://github.com/user-attachments/assets/21043f01-dadf-498d-8b20-96bbdc17c66b)a0001 LOGIN "toto" "totoche"

1. on vois que le premier envoie `* OK ` montre que le serveur est près a recevoir des requetes du client
2. `a0000` La commande AUTHENTICATE PLAIN avec une chaîne encodée en Base64 (dG90bwB0b3RvAHRvdG9jaGU=) est une étape dans le processus d'authentification IMAP.
3. l'authentification a été rejeter par le serveur `a0000 NO [AUTHENTICATIONFAILED] Authentication failed.`
4. ici on voit en clair le nom et le login `a0001 LOGIN "toto" "totoche"` on vois que le mot de passe de toto a été modifier on aurais aussi peu décoder la chaise en Base64 pour voir le probleme
5. même chose que `a0001 NO [AUTHENTICATIONFAILED] Authentication failed.`

* ici on vois une erreur `No such name`
![image](https://github.com/user-attachments/assets/f2a2173f-a0c9-4ccc-a2f4-70a9196bedc1)
si le nom de domain est vraiment dans le réseau alors il n'est propablement pas dans le fichier de zone


## Description du problème :
* on vois que le login de l'utilisateur n'est pas bon
se qui enpêche de consulter la mailbox
* petit erreur de résolution de nom sur smtp.woodytoys.lab
empeche de trouver l'adresse ip de smtp.woodytoys.lab

## Proposition de solution :

* il faut aller modifier sa dans le fichier .muttrc ou alors directement dans le serveur modifier le mot de passe de l'utilisateur toto
* ajouter une ligne dans le fichier de zone du soa et rajouter l'adresse ip de smtp.woodytoys.lab