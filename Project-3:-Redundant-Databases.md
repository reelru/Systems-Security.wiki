**References:**

[Installing MariaDB](https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-centos-7)

[Database replication](https://www.vpsserver.com/community/tutorials/9/setup-a-master-to-master-replication-between-two-mariadb-servers/)

[Setting up CephFS]()

# Redundant Databases

## IP Addresses
| Name   	| eth0        	| eth1        	| vip        	|
|--------	|-------------	|-------------	|-------------	|
| vyos01 	| 10.0.17.107 	| 10.0.5.2/24 	| 10.0.5.1, 10.0.17.77    |
| vyos02 	| 10.0.17.57  	| 10.0.5.3/24 	| 10.0.5.1, 10.0.17.77    |
| x-lan  	| 10.0.5.6    	|             	|             	|
| x-wan  	| 10.0.17.207 	|             	|             	|
| web01  	| 10.0.5.101    |             	| 10.0.5.100    |
| web02  	| 10.0.5.102    |             	| 10.0.5.100    |
| ad01   	| 10.0.5.5    	|             	|             	|
| wsk01  	| DHCP        	|             	|             	|
| ha01          | 10.0.5.11     | 10.0.5.12     | 10.0.5.10     |

## Web0X boxes configuration

*You must change the apache configuration so that it doesn't listen on port 80 first*

### Installing Media Wiki
```
yum install -y http://rpms.remirepo.net/enterprise/remi-release-7.rpm
yum install -y epel-release
yum-config-manager --disable remi-php54
yum config-manager --enable remi-php73
yum install -y mariadb-server mariadb php php-mysql php-pdo php-gd php-mbstring php-xml php-intl texlive 
systemctl enable mariadb
systemctl start mariadb
mysql_secure_installation
systemctl enable mariadb
mkdir /var/www/mediawiki
cd /var/www/mediawiki
wget https://releases.wikimedia.org/mediawiki/1.32/mediawiki-1.32.0.tar.gz
tar xf  mediawiki*.tar.gz 
mv mediawiki-1.32.0/* /var/www/mediawiki
mysql -u root -p
```
```
CREATE DATABASE media_wiki;
CREATE USER 'media_wiki'@'localhost' identified by '123';
GRANT ALL PRIVILEGES on media_wiki.* to 'media_wiki’@'localhost';
FLUSH PRIVILEGES;
quit;
```
Access your media wiki server by visiting 10.0.5.10X on the x-lan box. Go through the installation and download each of the LocalSettings.php files. SCP them to their respective web0X boxes and move them to /var/www/mediawiki/LocalSettings.php

### Setting up master<->master mariadb replication
*Start by changing selinux to disabled and targeted. (/etc/selinux/config)*

Add the following configuration to both web boxes:
```
server-id=X
log-bin
replicate-do-db=media_wiki
bind-address=10.0.5.10X
```
Then run: `systemctl restart mariadb`

**On web01:**
```
mysql -u root -p
```
```
CREATE USER 'master'@'web01' IDENTIFIED BY '123';
GRANT REPLICATION SLAVE ON *.* TO 'master'@'web01';
FLUSH PRIVILEGES;
SHOW MASTER STATUS;
```
Record the values of File and Position for later use.
*Ex: mariadb-bin.000001 and 645*

**On web02:**
```
CREATE USER 'master'@'web02' IDENTIFIED BY '123';
GRANT REPLICATION SLAVE ON *.* TO 'master'@'web02';
FLUSH PRIVILEGES;
SLAVE STOP;
CHANGE MASTER TO MASTER_HOST = '10.0.5.101', MASTER_USER = 'master', MASTER_PASSWORD = '123', MASTER_LOG_FILE = 'mariadb-bin.000001', MASTER_LOG_POS = 645;
SLAVE START;
SHOW MASTER STATUS;
```
Record the values of File and Position for later use.

**On web01:**
```
SLAVE STOP;
CHANGE MASTER TO MASTER_HOST = '10.0.5.102', MASTER_USER = 'master', MASTER_PASSWORD = '123', MASTER_LOG_FILE = 'mariadb-bin.000002', MASTER_LOG_POS = 635;
SLAVE START;
```
## Setting up a redundant backup serer

### Configuring ha01 and ha02
```
sudo -i
useradd ella
passwd ella
usermod -aG admin ella
vim /etc/netplan/<file>
netplan apply
```
