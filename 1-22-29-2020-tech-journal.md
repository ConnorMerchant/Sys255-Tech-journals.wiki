This week we did 2 labs one of which involved seeting up a DNS server and played around in the active directory for my VM network. One of the labs gve me trouble and we had to creat a new VM to replace the old one that still will not connect to the internet. this was the lab where we created a DNS server. the other lab was predominantly done in wireshark and examining packets. Some thing i learned were involved with DNS record types.  

Record types and a website with more information 
A- records are the most basic type with just the name tied to an IP address very simple used for ipv4
AAAA-recods are just like A but for ipv6. 
MX -records are mail exchange records used specifically for Email servers. 
NS - records are  for DNS servers for what zone they are authoritative over. Most important par of this is it allows delegation to other DNS servers
TXT- records are just text that hold information about the server and who it is tied to its more descriptive.
CNAME-records hold domain aliases so that one machine can have multiple names for different functions 
SRV- records are for locations of servers  not really used by modern programs 
