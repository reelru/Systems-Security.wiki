# Redundant Systems
## Network Table

| Name   	| eth0        	| eth1        	| vip        	|
|--------	|-------------	|-------------	|-------------	|
| vyos01 	| 10.0.17.107 	| 10.0.5.2/24 	| 10.0.5.1, 10.0.17.77    |
| vyos02 	| 10.0.17.57  	| 10.0.5.3/24 	| 10.0.5.1, 10.0.17.77    |
| x-lan  	| 10.0.5.6    	|             	|             	|
| x-wan  	| 10.0.17.207 	|             	|             	|
| web01  	| 10.0.5.100  	|             	|             	|
| wsk01  	| DHCP        	|             	|             	|

## Names

## Command History / Configuration
### vyos01 / vyos02
**Basics**
```
set system host-name vyos0x-ella
set system login user ella
set system login user ella authentication plaintext-password [password]
set system login user ella level admin
edit service dhcp-server shared-network-name "LAN" subnet 10.0.5.0/24
set failover local-address 10.0.5.x
set failover name 440
set failover peer-address 10.0.5.y
set failover status <secondary|primary>
set dns-server 8.8.8.8
set default-router 10.0.5.1
set start 10.0.5.150 stop 10.0.5.200
set lease 86400
exit 
set service dns forwarding listen-on eth1
set
```
**Networking**
```
set interfaces ethernet eth0 address 10.0.17.X7/24
set interfaces ethernet eth1 address 10.0.5.X/24
edit interfaces ethernet eth0 vrrp vrrp-group 157
set virtual-address 10.0.17.77
[set preempt true]
set priority 1XX
set sync-group wansync-group7
exit
edit interfaces ethernet eth1 vrrp vrrp-group 157
set virtual-address 10.0.5.1
[set preempt true]
set priority 1XX
set sync-group lansync-group7
exit
```
**SSH**
```
set service ssh port 22
set service ssh listen-address 10.0.5.X
set service ssh listen-address 10.0.17.X7
```
### web01
**Basics and Networking**
```
hostname web01-ella
adduser ella
passwd ella
usermod -aG wheel ella
sed -i 's/dhcp/static/g' /etc/sysconfig/network-scripts/ifcfg-ens192
sed -i 's/BOOT=no/BOOT=yes/g' /etc/sysconfig/network-scripts/ifcfg-ens192
echo "IPADDR=10.0.5.100" >> /etc/sysconfig/network-scripts/ifcfg-ens192
echo "NETMASK=255.255.255.0" >> /etc/sysconfig/network-scripts/ifcfg-ens192
echo "GATEWAY=10.0.5.1" >> /etc/sysconfig/network-scripts/ifcfg-ens192
echo "DNS1=10.0.5.1" >> /etc/sysconfig/network-scripts/ifcfg-ens192
echo "nameserver 10.0.5.1" >> /etc/resolv.conf
systemctl restart network
yum install -y httpd
echo "hi devin" > /var/www/html/index.html
firewall-cmd --add-port=80/tcp --permanent
firewall-cmd --reload
systemctl restart httpd
```
**SSH**
```
sed -i 's/#PermitRootLogin yes/PermitRootLogin no/g' /etc/ssh/sshd_config
firewall-cmd --add-port=22/tcp --permanent
firewall-cmd --reload
ssh-keygen
yum install -y git
cd /home/ella
git clone https://github.com/reelru/Systems-Security
cp .ssh/id_rsa.pub Systems-Security/id_rsa.pub
cd Systems-Security
git add .
git commit -m "Uploaded Public SSH Key"
git push origin master
```
**MFA**
```
yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
yum install -y google-authenticator
google-authenticator (y, y, n, y)
echo "auth required pam_google_authenticator.so" >> /etc/pam.d/sshd
sed -i 's/ChallengeResponseAuthentication no/ChallengeResponseAuthentication yes/g' /etc/ssh/sshd_config
systemctl restart sshd
sed -i 's/auth       sub/#auth sub/g' 
systemctl restart sshd
```


