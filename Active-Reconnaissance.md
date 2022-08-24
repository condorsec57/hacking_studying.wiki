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
  
### Hping3  
Hping3 is often referred to as a "packet crafting tool". That’s because it has the capability of creating just about any type of packet , both RFC (Request for Comment. These are the specifications of how protocols are supposed to work) compliant and non-RFC compliant.  
Unlike nmap, though, hping3 requires a bit more user input to be effective.  
![ri_144](https://user-images.githubusercontent.com/111603901/186434703-cebf7481-f7b9-49c5-8b37-ee70fa1e69e1.png)
Some interesting options here are :  
* -c count
* -i wait X number seconds
* -flood flood the target with packets
* -q quiet
* -a spoof the IP address
* -rand-source send packets with random source IP addresses
* -f fragment the packets
* -x set the more fragments flag in the IP header
* -y set the don’t fragment flag in the IP header  
Please also note that the default mode of hping3 is TCP packets.  
Unlike nmap that defaults to sending an ICMP ping, which can often be blocked by firewalls and gateways(and Windows).  
Take attention to the following options:  
* -p destination port
* -Q get the TCP sequence number
* -tcp-timestamp gets the TCP timestamp and converts it into days, hours and minutes.  