# Analyse de trace mail

## Consigne pour l'analyse de trace mail : 
1. la trace présente un échange intéressant illustrant le protocole choisi:
2. l'analyse explique les étapes de l'échange identifié:
3. l'analyse explique les rôles respectifs des machines intervenant dans l'échange
4. l'analyse explique les champs d'en-tête du protocole en illustrant sur base de trames provenant de la trace.
5. l'analyse montre, sur base de la trace, quelle protocole transport est utilisé avec quels numéros de port. L'étudiant justifie pourquoi le service transport choisi est adéquat pour le service applicatif concerné.
6. L'étudiant présente une trace comportant à la fois un envoi et une consultation de mail.  Il explique les différents services nécessaire pour le fonctionnement du mail.  Il détaille les différentes étapes de l'échange de mail, en illustrant à la fois sur base d'un schéma et sur base d'extraits détaillés et expliqués de la trace.  (conseil : faire la capture sur le labo du TP11). 

## Analyse de la trace SMTP:
* ici on va voir une trace smtp pour sa je vais analyser l'envoie d'un mail de la part de toto en telnet a tutu on va devoir suivre la trace
![image](https://github.com/user-attachments/assets/e57cee49-84bd-43d0-830c-b8d64f3b7fa3)
on peux voir que la trace utilise tcp pour initialiser une connexion

* on va suivre la trace SMTP 
![image](https://github.com/user-attachments/assets/34f800dd-ed7a-47fc-82b7-9966c8a006c2)

* voici l'echange qu'on observe .
![image](https://github.com/user-attachments/assets/3ab961b4-d9e7-4090-9682-fc01772d279d)
* chaque partie bleu est la réponse du serveur et rouge l'envoie de message par le client 
* `220 mail.woodytoys.lab ESMTP Postfix` signifie que le serveur est prêt.
* `HELO mail.woodytoys.lab` initialisation de l’échange, où le client s’identifie auprès du serveur. 
* `250 mail.woodytoys.lab` signifie que le serveur a transmis un message.
* `MAIL FROM: toto` indique que le début de l’envoi d’un email, avec la spécification de l’expéditeur
* `250 2.1.0 Ok` le message a été transmit au serveur
* `RCPT TO: tutu` Permet d’indiquer un destinataire. Elle peut être répétée plusieurs fois.
* `250 2.1.5 Ok` le message a été transmit au serveur
* `DATA` indique le début de l’envoi du courrier par le client. Pour signaler que cet envoi est terminé, le client devra envoyer une ligne composée d’un point unique (séquence <CR><LF>.<CR><LF>)
* `354 End data with <CR><LF>.<CR><LF>` c'est la réponse typique a la command DATA
* `here is an exemple of an email

let's end this message now.
.` le message que j'ai écrit
* `250 2.0.0 Ok: queued as CFCACC80C7` signifie la fin de mon message et que sa a bien été reçus au serveur
* `quit` la command qui permet de finir le message
* `221 2.0.0 Bye` Le serveur ferme son canal de transmission. 

## Analyse de la trace IMAP:
