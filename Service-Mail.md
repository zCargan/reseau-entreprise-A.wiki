# Besoins techniques

Le serveur mail doit gérer deux types d'adresses mails : 
* les adresses mail privées pour tous les employés : prenom.nom@academox.com
* les adresses mails génériques : infos@academox.com.

Ce service permettra aux employés d'envoyer et de recevoir des mails depuis les postes de l'entreprise ainsi qu'à domicile ou en déplacement.
Nous avons implémenté une infrastructure mail classique composé de :
- un serveur SMTP pour l'envoi des mails
- un serveur POP/IMAP pour la récupération des mails

# Solution installé
#### Serveur SMTP
Pour la partie SMTP, nous avons choisi d'implémenter Postfix. C'est un agent MTA, Mail Transfer Agent. Il est rapide, facile à administrer et sécurisé. Postfix ne gère que la partie SMTP, c'est-à-dire l'envoi du courrier, pour la réception.
#### Serveur POP/IMAP

Pour la partie POP/IMAP, c'est-à-dire la réception, nous avons choisi Dovecot. Lui aussi axé sur la sécurité, ses nombreuses fonctionnalités en font le serveur POP/IMAP le plus populaire. Il est également très facile à configurer, sollicite peu la mémoire et ne nécessite pas d'exigences particulières en matière d'administration.

## Etapes d'installation

Pour installer la solution, voici les étapes suivis :

- Création d'une base de données et de ses différentes tables
     - Insertion du domaine et des utilisateurs tests
- Installation de Postfix 
     - Compléter la configuration principale pour préciser les restrictions, la sécurisation (SSL/TLS, DKIM et les logs), SpamAssassin et pour lier l'authentification à Dovecot.
     - Configuration de mysql avec Postfix
- Installation et configuration de SpamAssassin
- Installation de Dovecot
     - Compléter la configuration principale pour préciser l'authentification, la Mailbox et la sécurisation SSL/TLS.
- Installation d'OpenDKim
     - Compléter la configuration principale
     - Générer la clé OpenDKim 
     - Rajouter les fichiers KeyTable, TrustedHosts et Signing Table.
- Configurer le FireWall pour rediriger les mails.