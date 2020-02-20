# Federated Identity Project
## Sources
[]()
[Redirecting to HTTPS](https://www.tecmint.com/redirect-http-to-https-on-apache/)
[]()

## Configuring HTTPS

**Prereqs: A certificate and key pair**

On both web boxes:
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
systemctl restart httpd
firewall-cmd --add-port=443/tcp --permanent
firewall-cmd --reload
```



