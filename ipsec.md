on blue(1st machine)

sudo apt-get update
sudo apt-get install ipsec-tools strongswan-starter
sudo apt-get install strongswan

on red(2nd machine)
sudo apt-get update
sudo apt-get install ipsec-tools strongswan-starter
sudo apt-get install strongswan


sudo nano /etc/ipsec.conf
conn red-to-blue
    authby=secret
    auto=route
    keyexchange=ikev2
    ike=aes128-md5-modp1024
    left=192.168.104.13
    right=192.168.104.14
    type=transport
    esp=aes128-sha1-modp1024!

paste in red

- **left=192.168.104.13** (YOUR machine - RED)
- **right=192.168.104.14** (FRIEND'S machine - BLUE)

sudo nano /etc/ipsec.conf
`bash`

conn blue-to-red
    authby=secret
    auto=route
    keyexchange=ikev2
    ike=aes128-md5-modp1024
    left=192.168.104.14
    right=192.168.104.13
    type=transport
    esp=aes128-sha1-modp1024!

paste in blue


sudo nano /etc/ipsec.secrets
192.168.104.13 192.168.104.14 : PSK "mysecretkey123"

(red ip)(blue ip)
on red

sudo nano /etc/ipsec.secrets
192.168.104.14 192.168.104.13 : PSK "mysecretkey123"

(blue)(red)
on blue

sudo ipsec start
sudo ipsec reload
sudo ipsec status
on both

sudo ipsec up red-to-blue
on red
sudo ipsec up blue-to-red
on blue

sudo tcpdump -i any -w ipsec_capture.pcap host 192.168.104.13
capture on blue

# -------- Test Connectivity from RED Machine --------
ping 192.168.104.14

# -------- Analyze Capture on BLUE Machine --------
wireshark ipsec_capture.pcap