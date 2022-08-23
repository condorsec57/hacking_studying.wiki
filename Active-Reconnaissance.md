Active reconnaissance uses specially crafted packets that we send to the target to illicit a response.  
Depending upon how the target responds, our tools can determine:  
1. Whether a port is open, closed or filtered;
2. Which services and what version is installed;
3. What operating system is installed;
4. The time since the last reboot (uptime).  
We will use the cli version of nmap.  
Basic scans:  
TCP scan: `nmap -sT 000.000.000.000`  
UDP scan: `nmap -sU 000.000.000.000`  
To personalize the ports, we'll use the `-p` option  
To get more information, we can add the `-A` switch  
We will also get information on the service version running on the computer  
