# Fichier named.conf

// Please read /usr/share/doc/bind9/README.Debian.gz for information on the 
// structure of BIND configuration files in Debian, *BEFORE* you customize 
// this configuration file.
//
// If you are just adding zones, please do that in /etc/bind/named.conf.local

options {

        directory "/var/cache/bind";

        //forwaders{
        // };

        dnssec-validation auto;

        auth-nxdomain no; #conform to RFC1035
        allow-query {any; };
        allow-recursion {none; };
        listen-on {any; };
        listen-on-v6 {any; };
        recursion no;
};

zone "academox.com" IN {
        type master;
        file "/etc/bind/db.academox";
        //allow-transfer {};
        //allow-update {};
};

# Fichier db.academox

$ORIGIN academox.com.
$TTL 604800

@       IN      SOA     ns.academox.com. root.academox.com. (
                        2006020201 ; Serial
                        43200 ; Refresh
                        7200 ; Retry
                        2419200 ; Expire
                        86400) ; Negative Cache TTL


; name serveur - NS record

@       IN      NS              ns.academox.com.
@       IN      MX      10      mail.academox.com.

; name serveur - A record

ns      IN      A       10.0.100.7
@       IN      A       10.0.100.6
;@      IN      AAAA    fe


; mail server

@       IN      A       10.0.100.5


mail    IN      A       10.0.100.5
www     IN      A       10.0.100.6

# Glue Record

academox         IN       NS          ns.academox.com
ns.academox      IN       A           10.0.100.7