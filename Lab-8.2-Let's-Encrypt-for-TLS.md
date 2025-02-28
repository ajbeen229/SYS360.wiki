## Acquiring a Sub-Domain

This lab will utilize a sub-domain from DuckDNS because it is a free service. Create a free account with the website and set up a new domain. Ensure to change the IP address to the public IP of your EC2 instance. We can check if it was created correctly by using `nslookup` on the newly created domain.

## Preparation

Now, we need the Extra Packages for Enterprise Linux repository for later when we install Certbot. Run the following commands to get the package, install it, then enable it.

```
sudo wget -r --no-parent -A 'epel-release-*.rpm' https://archives.fedoraproject.org/pub/archive/epel/7/x86_64/Packages/e/
sudo rpm -Uvh archives.fedoraproject.org/pub/archive/epel/7/x86_64/Packages/e/epel-release-*.rpm
sudo yum-config-manager --enable epel*
```

In the main Apache config file (`/etc/httpd/conf/httpd.conf`) add the following lines under the `Listen 80` directive, and replace the domain names with the actual names that were submitted to DuckDNS

```
<VirtualHost *:80>
    DocumentRoot "/var/www/html"
    ServerName "example.com" 
    ServerAlias "example.com" 
</VirtualHost>
```

## Installing Certbot

Certbot is a program that will allow us to obtain a certificate for our server through the Let's Encrypt program. Install and run Certbot. Enter a contact email and opt out of marketing. Activate HTTPS for all names.

```
sudo yum install -y certbot python2-certbot-apache
sudo certbot
```

It will then show a success screen, but our task is not over yet. The final step includes copying the information that was stored in `httpd-le-ssl.conf` into `conf.d/ssl.conf`. Note, the former file's path was mentioned in the success output. Copy the information to the bottom of the `ssl.conf` file. We should now be able to navigate to our site with a secure, verified connection!

> <img src=https://github.com/user-attachments/assets/688d212e-87a4-4a7c-8ee7-060555f028b5>
>
> _Secure connection to WordPress site_















