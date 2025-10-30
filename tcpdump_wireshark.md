Wireshark and tcpdump
# List available network interfaces
tcpdump -D

# Capture traffic on all interfaces
sudo tcpdump -i any

# Capture traffic only on main interface (example: enp1s0)
sudo tcpdump -i enp1s0

# Capture only HTTP (port 80) traffic
sudo tcpdump -i enp1s0 port 80

# Capture only 5 packets
sudo tcpdump -i enp1s0 -c 5

# Capture only TCP traffic
sudo tcpdump -i enp1s0 tcp

# Capture traffic coming FROM a specific IP
sudo tcpdump -i enp1s0 src 192.168.93.3

# Capture traffic going TO a specific IP
sudo tcpdump -i enp1s0 dst 192.168.93.3

# Capture SSH packets and save to file (port 22)
sudo tcpdump -i enp1s0 -xx -nnvvv port 22 > ssh.txt

# SSH into target system (use valid username & IP)
ssh apsit@192.168.93.3



------------

# setup 3 pc in netkit

vstart pc1 –-eth0=A 
vstart pc2 –-eth0=B
vstart pc3 –-eth0=C

Assign ipadd 
ifconfig eth0 192.168.11.1 "for pc 1"
ifconfig eth0 192.168.11.2 "for pc 2"
ifconfig eth0 192.168.11.3 "for pc 3"

On pc1
Ping 192.168.11.2

On pc2
tcpdump -i any #all traffic

On pc3
Ifconfig
Ifconfig eth0 promisc
Ifconfig
tcpdump -I any -n -xX host 192.168.11.2