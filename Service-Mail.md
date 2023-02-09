# Besoins techniques

Le serveur mail doit gérer deux types d'adresses mails : 
* les adresses mail privées pour tous les employés : prenom.nom@academox.com
* les adresses mails génériques : infos@academox.com.

Ce service permettra aux employés d'envoyer et de recevoir des mails depuis les postes de l'entreprise ainsi qu'à domicile ou en déplacement.
Nous avons implémenté une infrastructure mail classique composé de :
- un serveur SMTP pour l'envoi des mails
- un serveur POP/IMAP pour la récupération des mails

# Solution installée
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

# Configuration du service postfix

## Commencez par installer postfix dans votre conteneur 
```
apt install postfix postfix-mysql -y
```

### 1. Dans le fichier de configuration principale de postfix `/etc/postfix/main.cf`

Rajoutez les lignes suivantes afin de compléter la configuration principale

```bash
smtpd_banner = $myhostname ESMTP $mail_name (HappyGhost)
biff = no

# appending .domain is the MUA's job.
append_dot_mydomain = no

# Uncomment the next line to generate "delayed mail" warnings
#delay_warning_time = 4h

readme_directory = no

# See http://www.postfix.org/COMPATIBILITY_README.html -- default to 2 on
# fresh installs.
compatibility_level = 2

###Enabling SMTP for authenticated users,and handing off authentication to Dovecot 
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes

broken_sasl_auth_clients = yes

smtpd_sasl_authenticated_header = yes

virtual_transport = lmtp:unix:private/dovecot-lmtp

# Restrictions

smtpd_recipient_restrictions =
        permit_mynetworks,
        permit_sasl_authenticated,
        reject_unauth_destination 

smtpd_relay_restrictions =
        permit_mynetworks,
        permit_sasl_authenticated,
        defer_unauth_destination

myhostname = mail.academox.com
mydomain = academox.com
myorigin = $mydomain
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
mydestination = $myhostname, localhost.localdomain, localhost.academox.com, localhost
relayhost =
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
mailbox_size_limit = 0
recipient_delimiter = +
inet_interfaces = all
inet_protocols = all

# Handing off local delivery to Dovecot's LMTP, and telling it where to store mail
virtual_transport = lmtp:unix:private/dovecot-lmtp

# Virtual domains, users, and aliases
# These files contain the connection information for the MySQL lookup tables created in the MySQL in the Part 2
virtual_mailbox_domains = mysql:/etc/postfix/virtual-domains.cf
virtual_mailbox_maps = mysql:/etc/postfix/virtual-users.cf
virtual_alias_maps = mysql:/etc/postfix/virtual-aliases.cf,
        mysql:/etc/postfix/virtual-email2email.cf


# Even more Restrictions and MTA params
disable_vrfy_command = yes
strict_rfc821_envelopes = yes

smtpd_delay_reject = yes

smtpd_timeout = 30s
smtp_helo_timeout = 15s
smtp_rcpt_timeout = 15s
smtpd_recipient_limit = 40
minimal_backoff_time = 180s
maximal_backoff_time = 3h

# Reply Rejection Codes
invalid_hostname_reject_code = 550
non_fqdn_reject_code = 550
unknown_address_reject_code = 550
unknown_client_reject_code = 550
unknown_hostname_reject_code = 550
unverified_recipient_reject_code = 550
unverified_sender_reject_code = 550


#SSL/TLS
smtpd_use_tls = yes
smtpd_tls_auth_only = yes
#offrir tls sans obligation
smtp_tls_security_level = may 
smtpd_tls_security_level = may
smtpd_tls_cert_file=/etc/ssl/certs/academoxmail.pem
smtpd_tls_key_file=/etc/ssl/private/academoxmail.pem
smtpd_tls_session_cache_database = btree:/var/lib/postfix/smtpd_scache
smtp_tls_session_cache_database  = btree:/var/lib/postfix/smtp_scache
smtpd_tls_session_cache_timeout = 3600s

smtpd_tls_CApath = /etc/ssl/certs

#DKIM
milter_default_action = accept
milter_protocol = 6
smtpd_milters = inet:127.0.0.1:12345

non_smtpd_milters = $smtpd_milters

#LOG
maillog_file=/var/log/mail.log
```  
### 2. Dans le second fichier de configuration principale de postfix `/etc/postfix/master.cf`

Rajoutez les lignes suivantes afin de compléter la configuration.

```bash
smtp      inet  n       -       y       -       -       smtpd
  -o content_filter=spamassassin
  
submission inet n       -       y       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=may
  -o smtpd_sasl_auth_enable=yes
#  -o milter_macro_daemon_name=ORIGINATING
smtps     inet  n       -       y       -       -       smtpd
  -o syslog_name=postfix/smtps
  -o smtpd_tls_wrappermode=yes
  -o smtpd_sasl_auth_enable=yes
#628       inet  n       -       y       -       -       qmqpd
pickup    unix  n       -       y       60      1       pickup
cleanup   unix  n       -       y       -       0       cleanup
qmgr      unix  n       -       n       300     1       qmgr
#qmgr     unix  n       -       n       300     1       oqmgr
tlsmgr    unix  -       -       y       1000?   1       tlsmgr
rewrite   unix  -       -       y       -       -       trivial-rewrite
bounce    unix  -       -       y       -       0       bounce
defer     unix  -       -       y       -       0       bounce
trace     unix  -       -       y       -       0       bounce
verify    unix  -       -       y       -       1       verify
flush     unix  n       -       y       1000?   0       flush
proxymap  unix  -       -       n       -       -       proxymap
proxywrite unix -       -       n       -       1       proxymap
smtp      unix  -       -       y       -       -       smtp
relay     unix  -       -       y       -       -       smtp
        -o syslog_name=postfix/$service_name
#       -o smtp_helo_timeout=5 -o smtp_connect_timeout=5
showq     unix  n       -       y       -       -       showq
error     unix  -       -       y       -       -       error
retry     unix  -       -       y       -       -       error
discard   unix  -       -       y       -       -       discard
local     unix  -       n       n       -       -       local
virtual   unix  -       n       n       -       -       virtual
lmtp      unix  -       -       y       -       -       lmtp
anvil     unix  -       -       y       -       1       anvil
scache    unix  -       -       y       -       1       scache
postlog   unix-dgram n  -       n       -       1       postlogd
#

maildrop  unix  -       n       n       -       -       pipe
  flags=DRhu user=vmail argv=/usr/bin/maildrop -d ${recipient}

uucp      unix  -       n       n       -       -       pipe
  flags=Fqhu user=uucp argv=uux -r -n -z -a$sender - $nexthop!rmail ($recipient)

ifmail    unix  -       n       n       -       -       pipe
  flags=F user=ftn argv=/usr/lib/ifmail/ifmail -r $nexthop ($recipient)
bsmtp     unix  -       n       n       -       -       pipe
  flags=Fq. user=bsmtp argv=/usr/lib/bsmtp/bsmtp -t$nexthop -f$sender $recipient
scalemail-backend unix  -       n       n       -       2       pipe
  flags=R user=scalemail argv=/usr/lib/scalemail/bin/scalemail-store ${nexthop} ${user} ${extension}
mailman   unix  -       n       n       -       -       pipe
  flags=FR user=list argv=/usr/lib/mailman/bin/postfix-to-mailman.py
  ${nexthop} ${user}
##SPAMASSASSIN
spamassassin unix -     n       n       -       -       pipe
    user=spamd argv=/usr/bin/spamc -f -e
    /usr/sbin/sendmail -oi -f ${sender} ${recipient}

```
### 3. Configuration de mysql avec postfix

- Créez le fichier les fichiers suivants pour etablir la connexion entre mysql et postfix

```
nano /etc/postfix/virtual-domains.cf
nano /etc/postfix/virtual-users.cf
nano /etc/postfix/virtual-email2email.cf
naon /etc/postfix/virtual-forwardings.cf
```
- Dans le fichier `/etc/postfix/virtual-domains.cf` rajoutez les lignes suivantes et remplacer user, password, dbname par le user et password de votre base de données et dbname par le nom de votre base de données

```bash
user = academox
password = hypersecurise
dbname = mailbox
query = SELECT 1 FROM domains WHERE domain='%s'
hosts = 127.0.0.1
```
- Dans le fichier `/etc/postfix/virtual-users.cf` faites de même
```
user = academox
password = hypersecurise
dbname = mailbox
query = SELECT foldermail FROM users WHERE username='%s'
hosts = 127.0.0.1
```
- Dans le fichier `/etc/postfix/virtual-email2email.cf` faites de même
```
user = academox
password = hypersecurise
host = 127.0.0.1
dbname = mailbox
query = SELECT username FROM users WHERE username='%s'
```
- Faites de même dans le fichier `/etc/postfix/virtual-forwardings.cf`
```
user = academox
password = hypersecurise
dbname = mail
query = SELECT destination FROM forwardings WHERE source='%s'
hosts = 127.0.0.1
``` 
- Redémarrez le service postfix
```
service postfix restart
```

## Configuration de spamassassin

### Installation

- Exécutez la commande suivante sur votre terminal
```
apt install spamassassin spamc -y
``` 
- Créez le groupe et le user spamd 
```
groupadd spamd
useradd -g spamd -s /usr/sbin/nologin -d /var/log/spamassassin -m spamd
```
### Configuration

- Dans votre conteneur rajouter les lignes suivantes dans le fichier de configuration `/etc/spamassassin/local.cf`

```
rewrite_header Subject [*****SPAM*****]


#   Set the threshold at which a message is considered spam (default: 5.0)
#
required_score 5.0


#   Use Bayesian classifier (default: 1)
#
use_bayes 1


#   Bayesian classifier auto-learning (default: 1)
#
bayes_auto_learn 1


#   Some shortcircuiting, if the plugin is enabled
# 
ifplugin Mail::SpamAssassin::Plugin::Shortcircuit


endif # Mail::SpamAssassin::Plugin::Shortcircuit
```
- Configurer la configuration par défaut de spamassassin `/etc/default/spamassassin`
```


# Prior to version 3.4.2-1, spamd could be enabled by setting
# ENABLED=1 in this file. This is no longer supported. Instead, please
# use the update-rc.d command, invoked for example as "update-rc.d
# spamassassin enable", to enable the spamd service.
ENABLE=1


# SpamAssassin uses a preforking model, so be careful! You need to
# make sure --max-children is not set to anything higher than 5,
# unless you know what you're doing.
SAHOME="/var/log/spamassassin/"
OPTIONS="--create-prefs --max-children 5 --usernmae spamd --helper-home-dir ${SAHOME} -s ${SAHOME}spamd.log"

# Pid file
# Where should spamd write its PID to file? If you use the -u or
# --username option above, this needs to be writable by that user.
# Otherwise, the init script will not be able to shut spamd down.
#PIDFILE="/var/run/spamd.pid"
PIDFILE="${SAHOME}spamd.pid"


# Cronjob
# Set to anything but 0 to enable the cron job to automatically update
# spamassassin's rules on a nightly basis
CRON=1
```
-Vérifiez bien que dans les lignes suivantes se trouve dans le fichier `/etc/postfix/master`

```
smtp      inet  n       -       y       -       -       smtpd
  -o content_filter=spamassassin

##SPAMASSASSIN
spamassassin unix -     n       n       -       -       pipe
    user=spamd argv=/usr/bin/spamc -f -e
    /usr/sbin/sendmail -oi -f ${sender} ${recipient}
```
