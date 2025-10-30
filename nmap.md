sudo apt-get install nmap


nmap -sS 192.168.43.32 (SYN SCAN)

nmap -sT 192.168.43.32 (TCP SYN SCAN)

nmap -sU 192.168.43.32 (UDP SCAN)

nmap -sF 192.168.43.32 (FIN SCAN)

nmap -sV 192.168.43.32 (VERSION DETECTION)

---------

# 3. Scan multiple targets
sudo nmap -sn 192.168.43.32 192.168.43.169 192.168.43.10

# 4. Scan specific ports
sudo nmap -p 80,21,23 192.168.43.32

# 5. Show only open ports
sudo nmap --open 192.168.43.32

# 6. TCP SYN scan (stealth)
sudo nmap -sS 192.168.43.32

# 7. TCP connect() scan (full connect)
sudo nmap -sT 192.168.43.32

# 8. UDP scan
sudo nmap -sU 192.168.43.32

# 9. FIN scan
sudo nmap -sF 192.168.43.32

# 10. Service/version detection
sudo nmap -sV 192.168.43.32

# 11. OS detection
sudo nmap -O 192.168.43.32

# 12. Aggressive scan (OS + version + scripts + traceroute)
sudo nmap -A 192.168.43.32

# 13. Scan a CIDR subnet for ports (example: top 1000 ports on all hosts)
sudo nmap -sS 192.168.43.32/24

# 14. Scan a range of ports
sudo nmap -p 1-65535 192.168.43.32

# 15. Top ports (fast)
sudo nmap --top-ports 100 192.168.43.32