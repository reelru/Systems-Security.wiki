# Federated Identity Project
## Sources
[Setting up HTTPS](https://devops.ionos.com/tutorials/how-to-set-up-apache-web-server-on-centos-7/)

[Redirecting to HTTPS](https://www.tecmint.com/redirect-http-to-https-on-apache/)

[Google Login with Mediawiki](https://www.mediawiki.org/wiki/Extension:GoogleLogin)

## Configuring HTTPS

**Prereqs: A certificate and key pair**

### On both web boxes:

`vim /etc/httpd/conf/httpd.conf`

Change the ServerName value at the top so it has a .com or other tld name. I use .me. Add the following configuration as well.
```
NameVirtualHost *:80
<VirtualHost *:80>
   ServerName web-name.me
   Redirect / https://web-name.me
</VirtualHost>
```
`vim /etc/httpd/conf.d/ssl.conf`
```
DocumentRoot "/var/www/html"
ServerName web-name.me
SSLEngine on
SSLCertificateFile /etc/pki/tls/certs/localhost.crt
SSLCertificateKeyFile /etc/pki/tls/private/localhost.key
```
```
yum install -y mod_ssl
systemctl restart httpd
firewall-cmd --add-port=443/tcp --permanent
firewall-cmd --reload
```

### Edit the /etc/hosts file 

**xlan**

`10.0.5.100 web-ella.me`


**xwan**

`10.0.7.77 web-ella.me`


**web01 and web02**
```
10.0.5.100 web-name.me
10.0.5.101 web-name.me
10.0.5.102 web-name.me
```

## Login with Google Login

[Download](https://www.mediawiki.org/wiki/Special:ExtensionDistributor/GoogleLogin) the file from here. I am using mediawiki 1.23. The rest of this configuration assumes the tar archive is uncompressed and in the folder `/var/www/html/extensions`

### On both web boxes:
```
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
chmod +x /usr/local/bin/composer
PATH=$PATH:/usr/local/bin/composer
exit
sudo -i
cd /var/www/html/extensions/GoogleLogin/
composter update --no-dev
cd ../../maintenance
php update.php
cd
vim /var/www/html/LocalSettings.php
```
```
require_once "$IP/extensions/GoogleLogin/GoogleLogin.php";
$wgGLSecret = 'yoursecret';
$wgGLAppID = '*.apps.googleusercontent.com';
$wgShowExceptionDetails = true;
$wgInvalidUsernameCharacters = '%';
$wgUserrightsInterwikiDelimiter = '%';
$wgGroupPermissions['*']['autocreateaccount'] = true;
$wgGLAuthoritativeMode = 'true';
$wgGlAllowAccountCreation = true;
```



