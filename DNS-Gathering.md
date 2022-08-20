DNS can be queried directly by using `dig` or `nslookup`  
The dig command is simpler and provides more information and functionality, so we'll prefer using it  
For looking for the nameservers, we can use that command:  
`dig microsoft.com ns`  
For the mail servers, we'll use:  
`dig microsoft.com mx`  
Finally, we can attempt to do a zone transfer (in DNS terminology, a zone transfer is an update to DNS records) on microsoft.com by entering:  
`dig @75.75.75.75 microsoft.com axfr` where `@75.75.75.75` is the IP address of the DNS server.  
  
### Bruteforcing domains using dnsenum
To bruteforce a domain for subdomains, we can use already included wordlist:  
`dnsenum -f /usr/share/dnsenum/dns.txt kali.org`  
  
### Querying the Target’s DNS Cache to Determine its Antivirus Software  
When firms have their own DNS server, that server caches every DNS query from every employee. If we can examine the DNS cache, we can see  
every domain that has been queried. This means if we can examine the DNS cache, we can determine which AV software domain (Symantec, McAfee, Kaspersky, etc.) has been queried and which has not.  
Let's start my firing up Kali and starting recon-ng by typing in a terminal.  
`recon-ng > show modules`  
`recon-ng > use discovery/info_disclosure/cache_snoop`  
The rest of setup is like in metasploit.  



