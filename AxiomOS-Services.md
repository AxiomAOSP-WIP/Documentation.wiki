# Axiom Privacy Guard Service - Private DNS Server 

## Description
**[PrivateDNS, DNS Crypt Proxy, DNS filtering]**

Axiom Privacy Guard is a private DNS-based service consisting of two sub-services. The first is the DNS server itself. Our DNS server is based on the DNS over TLS technology using the SSL Let's Encrypt certificate and additionally DNSCrypt Proxy to additionally increase the security of sent queries.
In addition, the second sub-service allows you to block certain queries. Using appropriate filters, we block inquiries related to tracking systems, ads and malware. Currently, our database contains over 800,000 hosts that we block. Which provides an increased level of security while browsing the Internet. Our server is currently in the AWS infrastructure. By default, we block traffic on ports other than those required for the operation of services and we use additional security mechanisms such as firewall, fail2ban and others to protect against DDOS attacks. 
### Privacy of user data
The server is configured in such a way as not to save any data. The only things we log are the number of checked and rejected queries globally. And the names of the hosts you want to connect to. These DNS host names are stored for 72h for possible addition of new blocking rules.