# Network Security Lab: IP and MAC Spoofing

## IP Spoofing
### Prerequisites: Install Netkit-JH
#### 1. Download the Installation Script
You need to get the latest installation script from the Netkit-JH GitHub releases page.

- Go to the releases page: https://github.com/netkit-jh/netkit-jh/releases
- Find the latest release (e.g., v1.2.1)
- Download the `install-netkit-jh-vX.Y.Z.sh` file (where X.Y.Z is the version number)

#### 2. Give Execute Permissions
After downloading, you need to give the script permission to run:
```bash
# Replace with the exact filename you downloaded
chmod +x install-netkit-jh-v1.2.1.sh
```

#### 3. Run the Installer

Now, run the installer. It will install Netkit-JH in a directory called `netkit-jh` inside your home directory (`$HOME`):

```bash
# Replace with the exact filename
./install-netkit-jh-v1.2.1.sh
```

#### 4. Navigate to Netkit Directory

```bash
cd netkit-jh
```
---

### IP Spoofing Demonstration

#### Step 1: Setup Environment

Navigate to the netkit directory and check configuration:

```bash
cd netkit/
./check_configuration.sh
ls
```

Copy and execute the export commands shown after running the configuration check.

#### Step 2: Start Virtual Machines

Create three virtual PCs connected to the same network (collision domain A):

```bash
vstart pc1 --eth0=A
vstart pc2 --eth0=A
vstart pc3 --eth0=A
```

#### Step 3: Assign IP Addresses
Assign IP addresses to each PC:
**On pc1 terminal:**
```bash
ifconfig eth0 192.168.11.1
```
**On pc2 terminal:**
```bash
ifconfig eth0 192.168.11.2
```
**On pc3 terminal:**
```bash
ifconfig eth0 192.168.11.3
```

#### Step 4: Test Connectivity
**On pc1 terminal:**
```bash
ping 192.168.11.3
```

#### Step 5: Monitor Network Traffic

**On pc2 terminal:**
```bash
tcpdump -i any -xX icmp
```

**On pc3 terminal:**
```bash
tcpdump -i any -xX icmp
```

#### Step 6: Configure IP Spoofing

**On pc1 terminal:**

Set up iptables to spoof the source IP address:

```bash
iptables -t nat -A POSTROUTING -p icmp -j SNAT --to-source 192.168.11.2
```

#### Step 7: Execute Flooding Attack

**On pc1 terminal:**
Launch a flood attack with spoofed IP:
```bash
hping3 -1 --flood 192.168.11.3
```

#### Step 8: Observe Results

**On pc2 terminal:**
Monitor ICMP replies (pc3 will respond to pc2 thinking it's the source):
```bash
tcpdump -i any -n -xX icmp | grep reply
```
**On pc3 terminal:**
Monitor ICMP requests (will show requests coming from spoofed IP):

```bash
tcpdump -i any -n -xX icmp | grep request
```

--- 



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

check logs on PC2


