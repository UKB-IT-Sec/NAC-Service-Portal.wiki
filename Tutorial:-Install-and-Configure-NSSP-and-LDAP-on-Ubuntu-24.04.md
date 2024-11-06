This tutorial describes the complete setup process of an ldap server and the NSSP service on a single ubuntu 24.04 system.
# Setup LDAP Server
## Requirements and Definitions
1. Server must have a fixed IP-address: **IP_SERVER**
2. Server must have a unique hostname and FQDN: **HOSTNAME_SERVER** **FQDN_SERVER**
3. A valid TLS certificate and private Key: **CERT_SERVER** **PRIVATE_KEY_SERVER**
4. DNS Domain Name for ldap: EXAMPLE.ORG

## Network Setup
Set FQDN: `sudo hostnamectl set-hostname SERVER_FQDN`
add the following line to `/etc/fstab`
```
IP_SERVER HOSTNAME_SERVER FQDN_SERVER
```
You can check if the hostname is set correctly by using:
```
hostname -f
```

## Install Requirements
```
sudo apt update
sudo apt upgrade
sudo apt install slapd ldap-utils gnutls-bin ssl-cert schema2ldif
```
## Configure LDAP Server
```
sudo dpkg-reconfigure slapd
```
When asked set as follows:
Omit OpenLDAP server configuriation? -> NO
DNS domain name -> EXAMPLE.ORG

Set BASE and URI in `/etc/ldap/ldap.conf` as follows:
```
BASE    dc=EXAMPLE,dc=ORG
URI     ldaps://FQDN_SERVER
```

Restart slapd
```
sudo systemctl restart slapd
sudo systemctl status slapd
```

Check if ldap service is running
```
ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:///
```
## Setup TLS
Copy certificate of your ROOT CA to `/usr/share/ca-certificates/` and update certificate storage `sudo update-ca-certificates`
If you have an intermediate CA copy root certificate and intermidiate into one file and save it to /etc/ldap/CA.pam