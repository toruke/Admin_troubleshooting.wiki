# Analyse de trace mail

## Consigne pour l'analyse de trace mail : 
1. la trace présente un échange intéressant illustrant le protocole choisi:
2. l'analyse explique les étapes de l'échange identifié:
3. l'analyse explique les rôles respectifs des machines intervenant dans l'échange
4. l'analyse explique les champs d'en-tête du protocole en illustrant sur base de trames provenant de la trace.
5. l'analyse montre, sur base de la trace, quelle protocole transport est utilisé avec quels numéros de port. L'étudiant justifie pourquoi le service transport choisi est adéquat pour le service applicatif concerné.
6. L'étudiant présente une trace comportant à la fois un envoi et une consultation de mail.  Il explique les différents services nécessaire pour le fonctionnement du mail.  Il détaille les différentes étapes de l'échange de mail, en illustrant à la fois sur base d'un schéma et sur base d'extraits détaillés et expliqués de la trace.  (conseil : faire la capture sur le labo du TP11). 

## Analyse de la trace SMTP:
* Ici on va voir une trace smtp pour sa je vais analyser l'envoie d'un mail de la part de toto en telnet a tutu on va devoir suivre la trace
![image](https://github.com/user-attachments/assets/e57cee49-84bd-43d0-830c-b8d64f3b7fa3)
on peux voir que la trace utilise tcp pour initialiser une connexion

* On va suivre la trace SMTP 
![image](https://github.com/user-attachments/assets/34f800dd-ed7a-47fc-82b7-9966c8a006c2)

* Voici l'echange qu'on observe .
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
* here is an exemple of an email

let's end this message now.
. le message que j'ai écrit
* `250 2.0.0 Ok: queued as CFCACC80C7` signifie la fin de mon message et que sa a bien été reçus au serveur
* `quit` la command qui permet de finir le message
* `221 2.0.0 Bye` Le serveur ferme son canal de transmission. 

![image](https://github.com/user-attachments/assets/95f70de5-2c39-4f5d-b641-bbc3e5d8da30)
dans les echange
* ici j'ai pris un exemple pour montrez se que contient un packet SMTP on vois le message du serveur qui annonce la fin de la transmission.

## Analyse de la trace IMAP:
* Voici l'echange qu'on observe .
![image](https://github.com/user-attachments/assets/9ec96497-94f0-4e29-b87d-ae3ad8ee346f)
* On va suivre la trace IMAP:
![image](https://github.com/user-attachments/assets/97d8de85-edfe-4b58-9c4c-4200dfd7eb98)

* Voici l'echange qu'on observe .
![image](https://github.com/user-attachments/assets/602f771a-af19-4b86-8a22-57f25601b122)
![image](https://github.com/user-attachments/assets/3f7656a9-e0df-4067-b99c-a974ce3b1a3e)
![image](https://github.com/user-attachments/assets/eed06a03-c0b7-40ad-a06d-ebd4ed6d66d6)
* `* OK [CAPABILITY IMAP4rev1 SASL-IR LOGIN-REFERRALS ID ENABLE IDLE LITERAL+ AUTH=PLAIN] Dovecot (Ubuntu) ready.`
Cette ligne est un message de bienvenue envoyé par un serveur IMAP, en l'occurrence Dovecot 
* `a0000 AUTHENTICATE PLAIN dHV0dQB0dXR1AGNpc2Nv` message envoyer par le client 
* `a0000 OK [CAPABILITY IMAP4rev1 SASL-IR LOGIN-REFERRALS ID ENABLE IDLE SORT SORT=DISPLAY THREAD=REFERENCES THREAD=REFS THREAD=ORDEREDSUBJECT MULTIAPPEND URL-PARTIAL CATENATE UNSELECT CHILDREN NAMESPACE UIDPLUS LIST-EXTENDED I18NLEVEL=1 CONDSTORE QRESYNC ESEARCH ESORT SEARCHRES WITHIN CONTEXT=SEARCH LIST-STATUS BINARY MOVE SNIPPET=FUZZY PREVIEW=FUZZY LITERAL+ NOTIFY] Logged in`
message du serveur pour dire que le message a été accepter
* `a0001 CAPABILITY
a0002 ENABLE UTF8=ACCEPT
a0003 LIST "" ""` 
Le client vérifie les capacités du serveur.
Il active le support de UTF-8.
Il demande la liste des boîtes aux lettres au niveau racine.
* `* CAPABILITY IMAP4rev1 SASL-IR LOGIN-REFERRALS ID ENABLE IDLE SORT SORT=DISPLAY THREAD=REFERENCES THREAD=REFS THREAD=ORDEREDSUBJECT MULTIAPPEND URL-PARTIAL CATENATE UNSELECT CHILDREN NAMESPACE UIDPLUS LIST-EXTENDED I18NLEVEL=1 CONDSTORE QRESYNC ESEARCH ESORT SEARCHRES WITHIN CONTEXT=SEARCH LIST-STATUS BINARY MOVE SNIPPET=FUZZY PREVIEW=FUZZY LITERAL+ NOTIFY
a0001 OK Capability completed (0.001 + 0.000 secs).
a0002 OK Enabled (0.001 + 0.000 secs).
\* LIST (\Noselect) "/" ""
a0003 OK List completed (0.001 + 0.000 secs).`
le message pour accepter tout se qui a été demander précédament
* `a0004 SELECT "INBOX"` 
le client demande l'accès a la MailBox

* `* FLAGS (\Answered \Flagged \Deleted \Seen \Draft)
\* OK [PERMANENTFLAGS (\Answered \Flagged \Deleted \Seen \Draft \*)] Flags permitted.
\* 4 EXISTS
\* 4 RECENT
\* OK [UNSEEN 1] First unseen.
\* OK [UIDVALIDITY 1734454646] UIDs valid
\* OK [UIDNEXT 5] Predicted next UID
a0004 OK [READ-WRITE] Select completed (0.002 + 0.000 + 0.001 secs).`
en gros ses lignes accepte la demand
* `a0009 CLOSE
a0010 LOGOUT`
le client quit la mailbox et l'envoie au serveur 
* `
a0009 OK Close completed (0.002 + 0.000 + 0.001 secs).
* BYE Logging out
a0010 OK Logout completed (0.001 + 0.000 secs).`
le serveur deconnect le client fin de la transmission
![image](https://github.com/user-attachments/assets/f0431401-9151-47af-ad39-5477fed1a4de)
* voici un exemple pour montrez a quoi resemble chaque trame envoyer avec IMAP

### en résumé 4 étapes sont important a noter ici: 

    l’authentification (notez le mot de passe en clair, pratique à bannir aujourd’hui),
    la consultation de l’état de la boîte mail,
    la récupération de l’en-tête du premier message et le marquage de ce dernier comme “lu”,
    la fin de la conversation.
