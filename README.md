# DNS Server Configuration on RHEL (BIND9)

# NOTE :- The screenshots demonstrating the setup and testing of the DNS servers are organized in the repository as follows:

Primary-DNS/ – Contains screenshots of the master DNS configuration, zone files, and verification tests.

Secondary-DNS/ – Contains screenshots of the slave DNS configuration, zone transfers, and query tests.

## Overview
This project demonstrates the setup of a Master–Slave DNS architecture using BIND on RHEL within a local LAN environment.

It provides redundancy and reliability for internal name resolution by replicating DNS zones between two servers.

It includes forward zones and verification using `dig` and `nslookup`.


## Setup Steps - Primary/Master DNS Server

1. `Installed BIND`: yum install bind bind-utils -y

2. `DNS Server Configuration Overview`  - /etc/named.conf

Configured the BIND (named) service on RHEL to function as a local DNS server for the LAN environment.

The configuration includes:

`Listening Interfaces`:
The server is configured to listen for DNS requests on both the local loopback (127.0.0.1) and the LAN interface (192.168.0.110) using the listen-on directive.

`Access Control`:
Restricted query access to local clients only (localhost and 192.168.0.0/24) using the allow-query directive to enhance security and prevent external DNS abuse.

`Zone Definitions`:
Defined and configured a `Forward lookup zone` & `Reverse lookup zone` to resolve hostnames of local servers (e.g:- ns1.civilguru.com)

The Forward zone file is stored under /var/named/civilguru.com.db
The Reverse zone file is stored under /var/named/192.168.0.rev

Enabled zone transfer for redundancy between primary and secondary DNS servers within a LAN environment.

(`systemctl restart named`) to make sure the changes are updated successfully !
(`Systemctl status named.service`) to check the status of named

3. `Primary DNS` - 
    Created a Forward Lookup Zone File in /var/named/civilguru.com.db
    Created a Reverse Lookup Zone File in /var/named/192.168.0.rev

4. `Validate Configuration` : 

    named-checkconf
    named-checkzone civilguru.com /var/named/civilguru.com.db
    named-checkzone 0.168.192.in-addr.arpa /var/named/192.168.0.rev

5. `Allow DNS service through the firewall` : 

    firewall-cmd --permanent --add-service=dns
    firewall-cmd --reload

6. `Configure Local Resolver` :

    nameserver 192.168.0.110

(`systemctl enable named`) - To enable the `named` service
(`systemctl start named`) - To start the `named` service
(`systemctl status named`) - To check the status of `named` service

7. `Verify DNS Resolution` :

    dig @localhost ns1.civilguru.com & dig @localhost 192.168.0.110
    nslookup ns1.civilguru.com & nslookup 192.168.0.110

8. On the Slave DNS - 

    Configured a secondary DNS server to replicate zones from a primary server.

    Implemented forward and reverse DNS resolution for internal network hosts.

    Applied secure access control for DNS queries within the LAN.

    Ensured high availability and redundancy through automatic zone transfers.

    Verified DNS functionality using query testing, ensuring reliability and correctness.

8. ✅ Successfully configured a Master–Slave DNS architecture on RHEL using BIND.
    Both forward (civilguru.com) and reverse (0.168.192.in-addr.arpa) zones replicate automatically between servers (192.168.0.110 and 192.168.0.115) via zone transfer (AXFR).

9.  `Verified using dig for both A and PTR records.`
   







