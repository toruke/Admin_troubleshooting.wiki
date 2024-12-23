# Situation

## Identification du problème : 

Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL raccourcie "http://www" dans son navigateur.  Depuis peu, cela ne fonctionne plus.  

Récemment, le stagiaire a été renvoyé suite à une accumulation d'erreurs.  Il semblerait qu'il soit parti fâché, en laissant quelques "surprises" dans les configurations.  

Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?  


## Collecte des symptômes :
![image](https://github.com/user-attachments/assets/bacd01fc-3e43-418c-a307-d141e82cbe35)
on vois qu'on a une erreur il nous dit d'aller voir dans les logs
![image](https://github.com/user-attachments/assets/c2238991-83a5-4e8a-a9f5-2bfb88cbabc9)
on regarde ici dans les logs mais rien n'est affichier dedans peut-etre que les logs sont mal configurer et ne pointe pas vers c'est fichier 
![image](https://github.com/user-attachments/assets/07ed22a6-55ca-43e1-affe-abe7332179c1)
les logs sont bien référer c'est donc un autre probleme.

je me rappel qu'avant de commencer l'exercice on nous disait de bien regarder si certain fichier sont bien crée 
![image](https://github.com/user-attachments/assets/ae34ff04-f916-4c72-9ce5-6aee9ba7a16b)
il manquais bien les dossier 
    /etc/apache2/mods-enabled
    /etc/apache2/sites-enabled
et on voyais une erreur relative a mpm
* donc quand je démarre le service on vois sa 
![image](https://github.com/user-attachments/assets/e1993dc0-8513-4c33-adbb-f78075fe7412)
normalement le service ne devrait pas fonctionner sur la loopback mais sur tout le réseau `192.168.0.0/24`
allons voir si le service fonctionne réellement sur la loopback grace a netstat
![image](https://github.com/user-attachments/assets/45a6861d-ad59-401d-a914-6bc203cb08b0)
on vois que le service fonctionne sur l'adresse de la loopback
![image](https://github.com/user-attachments/assets/01a87c08-24fd-454c-a821-9eab2f6fb298)
tout se passe dans le fichier ports.conf:
![image](https://github.com/user-attachments/assets/8d2098fa-fe87-4ac2-937e-4344fe6d8122)

## Description du problème :
* dossier non crée ou supprimer et probleme avec tout les fichier de base sur le serveur web :`/etc/apache2/mods-enabled`,`/etc/apache2/sites-enabled` etc... crée des erreur et empeche de lancer les service apache2

* le service fonctionne sur la loopback il faudrait qu'il fonctionne sur tout le réseau local :`192.168.0.0/24` dans ports.conf 

## Proposition de solution :

* solution apporter ici crée les dossier en question 
![image](https://github.com/user-attachments/assets/22495782-f77b-4aff-9187-63ef6adad09d)

* solution modifier le fichier ports.conf avec a la place de `127.0.0.1` une *
![image](https://github.com/user-attachments/assets/2eff5d35-8b24-415e-b7f5-761fbed53bd1)
netstat pour voir que sela fonctionne