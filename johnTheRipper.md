sudo dpkg --configure -a
sudo apt-get update
sudo apt-get install john
john -test
sudo adduser testuser99
sudo cat /etc/shadow
copy the hash 
gedit t1.txt #paste in here
john t1.txt
john --show t1.txt