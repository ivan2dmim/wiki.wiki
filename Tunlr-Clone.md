# Self unblock.us

## bind9

`$ sudo apt-get install bind9`
    
Configure:

`/etc/bind/named.conf.options`
```nginx
options {
    directory "/var/cache/bind";
	forwarders {
        # these are the DNS servers from the VPS provider (look in /etc/resolv.conf if yours are different)
		8.8.8.8;
		8.8.4.4;
	};

	auth-nxdomain no;    # conform to RFC1035
	listen-on-v6 { any; };
	allow-query { trusted; };
	allow-recursion { trusted; };
	recursion yes;
	dnssec-enable no;
	dnssec-validation no;
};
```
`/etc/bind/named.conf.local`
```nginx
//
// Do any local configuration here
//

// Consider adding the 1918 zones here, if they are not used in your
// organization
//include "/etc/bind/zones.rfc1918";

// Manage the file logs
include "/etc/bind/named.conf.log";

include "/etc/bind/rndc.key";

acl "trusted" {
    x.x.x.x;        // internal IP here
                    // $ ip address show venet0 | grep venet0:0 | awk '{print $2}' | cut -d/ -f1
    127.0.0.1;
    y.y.y.y;        // Your ISP IP here (cable/DSL)
                    // use one of the following command (not from your VPS)
                    // $ curl http://ifconfig.me 2> /dev/null
                    // $ curl http://checkip.dyndns.org 2> /dev/null | cut -d: -f2 | cut -d'<' -f1 | tr -d ' '
};

include "/etc/bind/zones.override";
```
`/etc/bind/named.conf.log`
```nginx
logging {
    channel bind_log {
        file "/var/log/bind.log" versions 5 size 30m;
        severity info;
        print-time yes;
        print-severity yes;
        print-category yes;
    };
    category default { bind_log; };
    category queries { bind_log; };
};
```
`/etc/bind/zones.override`
```nginx
zone "netflix.com." {
    type master;
    file "/etc/bind/db.override";
};
zone "pandora.com." {
    type master;
    file "/etc/bind/db.override";
};
```
`/etc/bind/db.override`
```
;
; BIND data file for overridden IPs
;
$TTL  86400
@   IN  SOA ns1 root (
            2012100401  ; serial
            604800      ; refresh 1w
            86400       ; retry 1d
            2419200     ; expiry 4w
            86400       ; minimum TTL 1d
            )

; need at least a nameserver
@   IN  NS  ns1
; specify nameserver IP address
ns1 IN  A   x.x.x.x                ; external IP from venet0:0
; provide IP address for domain itself
@   IN  A   x.x.x.x                ; external IP from venet0:0
; resolve everything with the same IP address as ns1
*   IN  A   x.x.x.x                ; external IP from venet0:0
```

Setup log file

```
sudo touch /var/log/bind.log
sudo chown bind:adm /var/log/bind.log
sudo chmod 640 /var/log/bind.log
```

Log rotation

`/etc/logrotate.d/bind-local`
```
/var/log/bind.log {
    daily
    copytruncate
    missingok
    rotate 90
    compress
    notifempty
    create 640 bind adm
}
```

Restart service

`sudo service bind9 restart`

## SNI Proxy

Install required packages

```
sudo apt-get update
sudo apt-get install autotools-dev cdbs debhelper dh-autoreconf dpkg-dev devscripts gettext libev-dev libpcre3-dev pkg-config fakeroot
```

UDNS is currently not available in Debian stable, but a package can be easily built from the Debian testing or Ubuntu source packages:

```
cd /usr/src
sudo mkdir udns_packaging
cd udns_packaging
sudo wget http://archive.ubuntu.com/ubuntu/pool/universe/u/udns/udns_0.4-1.dsc
sudo wget http://archive.ubuntu.com/ubuntu/pool/universe/u/udns/udns_0.4.orig.tar.gz
sudo wget http://archive.ubuntu.com/ubuntu/pool/universe/u/udns/udns_0.4-1.debian.tar.gz
sudo tar xfz udns_0.4.orig.tar.gz
cd udns-0.4/
sudo tar xfz ../udns_0.4-1.debian.tar.gz
sudo dpkg-buildpackage
cd ../..
sudo dpkg -i udns_packaging/libudns-dev_0.4-1_amd64.deb udns_packaging/libudns0_0.4-1_amd64.deb
```

Build and install SNI Proxy

```
cd /usr/src
sudo git clone https://github.com/dlundquist/sniproxy.git
cd sniproxy/
sudo ./autogen.sh && sudo dpkg-buildpackage
cd ..
sudo dpkg -i sniproxy_*.deb
```
Enable SNI Proxy

`sudo sed -ri 's/(^ENABLED=)0$/\11/' /etc/default/sniproxy`

Start deamon and check status

```
sudo service sniproxy start
sudo service sniproxy status
```
