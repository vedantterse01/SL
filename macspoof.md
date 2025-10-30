## MAC SPOOF
sudo su 
ufw disable 
iptables -F 
iptables -L INPUT 
iptables -L OUTPUT 
sudo apt install arpwatch
service arpwatch restart
service  arpwatch status 
arp -e

ping 192.168.x.x(neighbour’s ip) 

in neigbours pc run 
tail -f /var/log/syslog



on pc1 change the mac and ping again
sudo ifconfig enp4s0 hw ether 18:60:24:a9:23:bb(mac) #change last two

ping 192.168.x.x(neighbour’s ip)

in the logs 