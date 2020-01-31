# Redundant Web Services

*I did not use the ha load-balancers for this configuration.*

## Network Table
| Name   	| eth0        	| eth1        	| vip        	|
|--------	|-------------	|-------------	|-------------	|
| vyos01 	| 10.0.17.107 	| 10.0.5.2/24 	| 10.0.5.1, 10.0.17.77    |
| vyos02 	| 10.0.17.57  	| 10.0.5.3/24 	| 10.0.5.1, 10.0.17.77    |
| x-lan  	| 10.0.5.6    	|             	|             	|
| x-wan  	| 10.0.17.207 	|             	|             	|
| web01  	| **10.0.5.101**|             	| **10.0.5.100**    |
| **web02**  	| **10.0.5.102**|             	| **10.0.5.100**    |
| ad01   	| 10.0.5.5    	|             	|             	|
| wsk01  	| DHCP        	|             	|             	|

## Bringing up web02
```
hostname web02-ella
adduser ella
passwd ella
usermod -aG wheel ella
sed -i 's/dhcp/static/g' /etc/sysconfig/network-scripts/ifcfg-ens192
sed -i 's/BOOT=no/BOOT=yes/g' /etc/sysconfig/network-scripts/ifcfg-ens192
echo "IPADDR=10.0.5.102" >> /etc/sysconfig/network-scripts/ifcfg-ens192
echo "NETMASK=255.255.255.0" >> /etc/sysconfig/network-scripts/ifcfg-ens192
echo "GATEWAY=10.0.5.1" >> /etc/sysconfig/network-scripts/ifcfg-ens192
echo "DNS1=10.0.5.1" >> /etc/sysconfig/network-scripts/ifcfg-ens192
echo "nameserver 10.0.5.1" >> /etc/resolv.conf
systemctl restart network
yum install -y httpd
systemctl enable httpd
systemctl start httpd
echo "hi devin" > /var/www/html/index.html
firewall-cmd --add-port=80/tcp --permanent
firewall-cmd --reload
systemctl restart httpd
sed -i 's/#PermitRootLogin yes/PermitRootLogin no/g' /etc/ssh/sshd_config
firewall-cmd --add-port=22/tcp --permanent
firewall-cmd --reload
ssh-keygen
yum install -y git
cd /home/ella
git clone https://github.com/reelru/Systems-Security
mkdir .ssh
cp Systems-Security/id_rsa.pub .ssh/authorized_keys
chmod 755 .ssh -R
yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
yum install -y google-authenticator
su ella
google-authenticator (y, y, n, y)
echo "auth required pam_google_authenticator.so" >> /etc/pam.d/sshd
sed -i 's/ChallengeResponseAuthentication no/ChallengeResponseAuthentication yes/g' /etc/ssh/sshd_config
systemctl restart sshd
sed -i 's/auth       sub/#auth sub/g' 
systemctl restart sshd
```

## Setting up IP Sharing (PCS Cluster)

### On both web01 and web02:
```
yum install pcs pacemaker fence-agents-all -y
firewall-cmd --add-service=high-availability --permanent
firewall-cmd --list-all
passwd hacluster
systemctl enable pcsd
systemctl start pcsd
```
### Do this after following the steps above for **both** machines:
```
pcs cluster auth 10.0.5.101 10.0.5.102
```

### On just web01:
```
pcs cluster setup --start --force --name webserver 10.0.5.101 10.0.5.102
pcs cluster enable --all
pcs resource create VirtualIP IPaddr2 ip=10.0.5.100 cidr_netmask=24 --group webserverRG
```

### On both again:
```
pcs property set stonith-enabled=false
systemctl restart pcsd
```

## Finally, on both Vyos machines:
```
set nat destination rule 10 destination port 80
set nat destination rule 10 protocol tcp
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 translation address 10.0.5.100
```