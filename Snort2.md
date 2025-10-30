sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install snort

sudo vi +45 /etc/snort/snort.conf
ipvar HOME_NET 192.168.96.0/24 #paste 

sudo vi +104 /etc/snort/snort.conf
paste this->
var RULE_PATH /etc/snort/rules
var SO_RULE_PATH /etc/snort/so_rules
var PREPROC_RULE_PATH /etc/snort/preproc_rules
var WHITE_LIST_PATH /etc/snort/rules/iplists
var BLACK_LIST_PATH /etc/snort/rules/iplists

sudo vi +545 /etc/snort/snort.conf
include $RULE_PATH/local.rules

sudo gedit /etc/snort/rules/local.rules
alert icmp any any -> $HOME_NET any (msg:"ICMP test"; sid:1000001; rev:1;)

sudo snort -T -c /etc/snort/snort.conf
sudo snort -A console -c /etc/snort/snort.conf

ping ur ip from friend

cd /var/log/snort
tail -f /var/logs/snort/alert
watch logs



