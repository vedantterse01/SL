Exp2 - SQUID Proxy
# ============================
# ✅ SQUID PROXY CONFIGURATION
# ============================

# Step 1: Install SQUID
sudo apt-get update -y
sudo apt-get install squid apache2-utils -y

# Step 2: Check SQUID Status
sudo systemctl status squid

# Step 3: Backup Default Configuration
sudo cp /etc/squid/squid.conf /etc/squid/squid.conf.bkp

# Step 4: Edit Configuration File
sudo nano /etc/squid/squid.conf
# Paste the below config and save (CTRL+O, ENTER, CTRL+X)

##########################################
# ✅ SQUID CONFIG FILE (COPY THIS PART) ✅
##########################################

# Allow local network
acl localhost src 127.0.0.1/32
acl localnet src 192.168.0.0/16

# Authentication configuration
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/passwd
auth_param basic credentialsttl 30 minutes
auth_param basic realm APSIT-Proxy

# Authentication ACL
acl ncsa_users proxy_auth REQUIRED

# Allow authenticated users
http_access allow localnet ncsa_users
http_access allow localhost

# Deny others
http_access deny all

# Visible proxy name
visible_hostname APSIT-Proxy-Server

##########################################
# ✅ END CONFIG
##########################################


# Step 5: Create Authentication User
cd /etc/squid
sudo htpasswd -c /etc/squid/passwd Abhi
# (Enter password twice)

# Step 6: Restart SQUID
sudo systemctl restart squid
sudo systemctl enable squid

# Step 7: Configure Firefox Proxy
# Manual:
# Firefox → Settings → Network Settings → Manual Proxy:
# HTTP Proxy: <Your IP from ifconfig / ip a>
# Port: 3128 → Use this proxy for all protocols → OK

# Step 8: Test Logs (See authentication & browsing)
sudo tail -f /var/log/squid/access.log

# Step 9: Block specific website (optional example)
echo "acl blocksite dstdomain .facebook.com" | sudo tee -a /etc/squid/squid.conf
echo "http_access deny blocksite" | sudo tee -a /etc/squid/squid.conf
sudo systemctl restart squid
sudo grep facebook /var/log/squid/access.log




------------------------- other refrence ------------------------


sudo apt update
sudo apt -y install squid apache2-utils net-tools
cd /etc/squid 
sudo cp /etc/squid/squid.conf squid.conf.copy
sudo gedit /etc/squid/squid.conf
- remove everything ans paste below content:
-----------START-----------
# ===============================
# Minimal Authenticated Proxy Lab
# ===============================

# Listen on default port
http_port 3128

# Use basic auth with htpasswd file
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/.htpasswd
auth_param basic children 5
auth_param basic realm Squid Basic Authentication
auth_param basic credentialsttl 5 hours

# Define ACLs
acl localhost src 127.0.0.1/32
acl to_localhost dst 127.0.0.0/8
acl authenticated proxy_auth REQUIRED
acl lan src 192.168.0.0/16 10.0.0.0/8 172.16.0.0/12

# ===============================
# Access rules
# ===============================

# allow localhost (system itself)
http_access allow localhost

# allow LAN users who authenticate
http_access allow lan authenticated

# deny all others
http_access deny all

# ===============================
# Privacy / header stripping
# ===============================
request_header_access Referer deny all
request_header_access X-Forwarded-For deny all
request_header_access Via deny all
request_header_access Cache-Control deny all
forwarded_for off

# ===============================
# Misc options
# ===============================
visible_hostname detox-proxy
cache_mgr admin@localdomain

-----------END-----------
sudo htpasswd -c /etc/squid/.htpasswd krish
sudo systemctl restart squid
- go to firefox Browser in settings search for Proxy
- add your system ip and port as 3128 click on ok .
- tick the check box Also use this proxy for HTTPS
