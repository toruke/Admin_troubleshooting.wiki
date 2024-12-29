## Identification du problème : 

Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL raccourcie "http://www" dans son navigateur.  Depuis peu, cela ne fonctionne plus.  

Récemment, le stagiaire a été renvoyé suite à une accumulation d'erreurs.  Il semblerait qu'il soit parti fâché, en laissant quelques "surprises" dans les configurations.  

Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?  

## Collecte des symptômes :
* En regardant la trace de la première partie, on observe des trames DNS :  
  ![image](https://github.com/user-attachments/assets/9f6bd519-aa23-40bb-b229-04a59214bd7f)  
  ![image](https://github.com/user-attachments/assets/805ddae7-0856-4045-902a-df4c8698bee4)  
  Ici, on voit que les RR (Resource Records) sont `A` et `AAAA`, correspondant respectivement à IPv4 et IPv6. Pour `A`, on constate qu'il donne l'adresse du serveur mail.

* Observons maintenant les paquets IMAP :  
  ![image](https://github.com/user-attachments/assets/ceb483cf-aae0-4e71-b897-812199dfaf56)  
  ![image](https://github.com/user-attachments/assets/21043f01-dadf-498d-8b20-96bbdc17c66b)

  - Le premier envoi `* OK` indique que le serveur est prêt à recevoir des requêtes du client.
  - `a0000` : La commande `AUTHENTICATE PLAIN` avec une chaîne encodée en Base64 (`dG90bwB0b3RvAHRvdG9jaGU=`) fait partie du processus d'authentification IMAP.
  - L'authentification est rejetée par le serveur avec le message :  
    ```
    a0000 NO [AUTHENTICATIONFAILED] Authentication failed.
    ```
  - Dans la commande suivante, `a0001 LOGIN "toto" "totoche"`, on peut voir le login et le mot de passe de l'utilisateur en clair. On observe que le mot de passe de `toto` a probablement été modifié. La chaîne encodée en Base64 pourrait également être décodée pour analyser le problème.
  - La réponse suivante montre le même échec :  
    ```
    a0001 NO [AUTHENTICATIONFAILED] Authentication failed.
    ```

* Enfin, on observe une erreur DNS `No such name` :  
  ![image](https://github.com/user-attachments/assets/f2a2173f-a0c9-4ccc-a2f4-70a9196bedc1)  
  Cela indique que si le nom de domaine est réellement présent sur le réseau, il est probablement absent du fichier de zone DNS.

---

## Description du problème :
* Le login de l'utilisateur est incorrect, ce qui empêche la consultation de la mailbox.  
* Une erreur de résolution de nom sur `smtp.woodytoys.lab` empêche de trouver l'adresse IP correspondante.on pourrais imaginer que le service postfix tourne sur se serveur il vaudrais donc réglé le probleme pour pouvoir envoyer des mail.

---

## Proposition de solution :
* Modifier les informations de login :  
  - Corriger cela dans le fichier `.muttrc`.  
  - Ou bien modifier directement le mot de passe de l'utilisateur `toto` sur le serveur mail.

* Ajouter une ligne dans le fichier de zone DNS du serveur SOA pour inclure l'adresse IP de `smtp.woodytoys.lab`.
