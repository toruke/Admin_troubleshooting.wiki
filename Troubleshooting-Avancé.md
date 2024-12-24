# Situation

## Identification du problème : 

Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL raccourcie "http://www" dans son navigateur.  Depuis peu, cela ne fonctionne plus.  

Récemment, le stagiaire a été renvoyé suite à une accumulation d'erreurs.  Il semblerait qu'il soit parti fâché, en laissant quelques "surprises" dans les configurations.  

Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?  


## Collecte des symptômes :

1. Regardons si toutes les adresses sont joignables. Pour cela, je vais utiliser un ping et un dig pour voir ce qui ne fonctionne pas :

![image](https://github.com/user-attachments/assets/f25e14d4-4b5a-4ece-abbc-8015a7168141)
![image](https://github.com/user-attachments/assets/635dfd37-8893-4a88-acbe-b40db8d545ef)

On voit qu'il y a un problème pour joindre le serveur www. Regardons via Wireshark.

![image](https://github.com/user-attachments/assets/2f79d8e2-9d69-495c-b218-cb4a3093d77e)

On voit que la réponse donnée est 192.168.0.7. Il y a bien une résolution du nom de domaine, mais ce n'est pas la bonne adresse. Si je regarde directement sur le serveur www, j'obtiens ceci :

![image](https://github.com/user-attachments/assets/437b0c62-928c-44be-91e2-5dbd75a7037f)

Il faut donc aller modifier cela dans les fichiers de zone du SOA.

![image](https://github.com/user-attachments/assets/c302cc3f-1ee9-458e-9bbf-6f84bad35759)

On vérifie si tout est bon.

![image](https://github.com/user-attachments/assets/3f14b61f-79b3-4d75-8ddd-45f9db6f3b96)

On peut utiliser la commande `rndc flush` sur le résolveur pour vider son cache, puis lancer service named reload pour relancer le service.

![image](https://github.com/user-attachments/assets/b08c348c-f81f-45a5-9e32-2e5e0cf3b87c)


## suite

2. On voit qu'on a une erreur, qui nous demande d'aller voir dans les logs.

![image](https://github.com/user-attachments/assets/bacd01fc-3e43-418c-a307-d141e82cbe35)
![image](https://github.com/user-attachments/assets/c2238991-83a5-4e8a-a9f5-2bfb88cbabc9)

On regarde dans les logs, mais rien n'est affiché dedans. Peut-être que les logs sont mal configurés et ne pointent pas vers les bons fichiers.

![image](https://github.com/user-attachments/assets/07ed22a6-55ca-43e1-affe-abe7332179c1)

Les logs sont bien référencés, donc c'est un autre problème.

Je me rappelle qu'avant de commencer l'exercice, on nous avait dit de bien vérifier si certains fichiers étaient correctement créés.

![image](https://github.com/user-attachments/assets/ae34ff04-f916-4c72-9ce5-6aee9ba7a16b)

Il manquait bien les dossiers suivants :
    * `/etc/apache2/mods-enabled`
    * `/etc/apache2/sites-enabled`
Et on voyait une erreur relative à mpm.

## suite

3. donc quand je démarre le service on vois sa 

![image](https://github.com/user-attachments/assets/e1993dc0-8513-4c33-adbb-f78075fe7412)

normalement le service ne devrait pas fonctionner sur la loopback mais sur tout le réseau `192.168.0.0/24`
allons voir si le service fonctionne réellement sur la loopback grace a netstat

![image](https://github.com/user-attachments/assets/45a6861d-ad59-401d-a914-6bc203cb08b0)

on vois que le service fonctionne sur l'adresse de la loopback

![image](https://github.com/user-attachments/assets/01a87c08-24fd-454c-a821-9eab2f6fb298)

tout se passe dans le fichier ports.conf et www-woodytoys-lab.conf:

![image](https://github.com/user-attachments/assets/8d2098fa-fe87-4ac2-937e-4344fe6d8122)
![image](https://github.com/user-attachments/assets/3f851299-71d7-4280-aaaa-8f2a39c599b5)

on peux tester de voir si le site fonctionne avec links `http://www.woodytoys.lab` pour commencer 

![Capture d’écran du 2024-12-24 10-33-09](https://github.com/user-attachments/assets/a2ca8676-3558-4e6e-ada2-976bbdfa6d16)
![image](https://github.com/user-attachments/assets/172b145f-c6a8-4325-8259-3d821e8ac07a)
### Suite

4. on a bien accès au site voyons avec la command : `links http://www`
je lance wireshark sur le client qui va la command voici se que wireshark renvoie 

![image](https://github.com/user-attachments/assets/84dfbbc1-8532-4cec-a222-321f8d84b0e7)

on vois ici que le client envoie `www.woodytoys.tab` a la place de `www.woodytoys.lab` tout se passe sur le post clients donc l'erreur viens certainement du poste clients directeur
le client directeur utilise enfait un fichier resolv.conf qui permet au lieu d'utiliser le nom de domain complain FQDN le nom de la machine directement www mais le fichier a été altéré il faut donc le modifier a nouveau 

![image](https://github.com/user-attachments/assets/04d01553-ede2-47f9-b6ea-4a02c6afb4a5)
![image](https://github.com/user-attachments/assets/6488105a-ac11-4944-a50f-10b58d88c4ac)
![image](https://github.com/user-attachments/assets/ca47e709-b570-4807-a2ee-e90a392b5240)
![image](https://github.com/user-attachments/assets/893d7bf6-8a91-425f-a719-d9fa4d9b72f0)

voila le probleme a été résolue le directeur peux a nouveau utiliser www.woodytoys.lab sans devoir préciser woodytoys.lab


## Description du problème :
1. le premier probleme : c’est que dans le fichier de zone du soa il y a une mauvais adresses écrite et donc le serveur est injoignable car il cherche l'adresse 192.168.0.7 alors que cette machine n'existe pas

2. deuxieme probleme : dossier non crée ou supprimer et probleme avec tout les fichier de base sur le serveur web :`/etc/apache2/mods-enabled`,`/etc/apache2/sites-enabled` etc... crée des erreur et empeche de lancer les service apache2

3. le service fonctionne sur la loopback il faudrait qu'il fonctionne sur tout le réseau local :`192.168.0.0/24` dans ports.conf 
4. le poste directeur a un fichier qui a été modifier /etc/resolv.conf on a l'adresse qui n'est plus woodytoys.lab mais woodytoys.tab se qui empeche d'accéder a la page web avec la command `links http://www`

## Proposition de solution :

1. modifier le fichier de zone changer le 7 par un 4 car c'est l'adresse du serveur www

2. solution apporter ici crée les dossier en question 

![image](https://github.com/user-attachments/assets/22495782-f77b-4aff-9187-63ef6adad09d)

3. solution modifier le fichier ports.conf avec a la place de `127.0.0.1` une *

![image](https://github.com/user-attachments/assets/2eff5d35-8b24-415e-b7f5-761fbed53bd1)

netstat pour voir que sela fonctionne

4. modifier dans le fichier la ligne ou il est écrite woodytoys.tab par woodytoys.lab