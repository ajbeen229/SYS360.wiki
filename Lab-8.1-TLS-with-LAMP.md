# Enabling TLS

This lab is focused on enabling TLS and hardening protocol support and traffic encryption. To begin, add TLS support:

```
sudo yum install -y mod_ssl
```

Within one of the new directories that was created, `/etc/pki/tls/certs`, we can run the `./make-dummy-cert` script to create a self-signed certificate for our server to use in the meantime.

Now, we'll be dealing with the SSL configuration under `/etc/http/conf.d/ssl.conf`. Since we don't have a separate private key file, we first need to comment out the following line

```
SSLCertificateKeyFile /etc/pki/tls/private/localhost.key
```

and restart the Apache service. Our server should now support TLS encryption! We can check this by adding `https://` at the beginning of the public DNS address for our EC2 instance. Furthermore, because we are using a self-signed certificate, a warning will appear when attempting to connect. Proceed!

> <img src=https://github.com/user-attachments/assets/04fe66a9-5912-4b29-a0dd-86824e7ca3ea>
>
> _Browsing to WordPress site using https_

## Hardening

[This](https://www.ssllabs.com/ssltest/) link can be used to test the strength of a server's SSL configuration. To fix the initial configuration we'll be changing the following issues:

* Which protocols to use
* Which ciphers to use

### Protocols

To correct the protocol issue, find and comment out the first line, and add the second below it:

```
#SSLProtocol all -SSLv3
SSLProtocol -SSLv2 -SSLv3 -TLSv1 -TLSv1.1 +TLSv1.2
```

This tells the server to only used TLS version 1.2, as it is a more updated and secure version of TLS.

### Ciphers

There is another tool called [Mozilla SSL Configuration Generator](https://mozilla.github.io/server-side-tls/ssl-config-generator/) that we can use to generate a list of ciphers to use based on server version and SSL version. To find these values, we can run the commands

```
yum list installed | grep httpd
yum list installed | grep openssl
```

Input the version numbers into the link above and copy the `SSLCipherSuite` information into the line that begins with `SSLCipherSuite`. It should look something like this:

> <img src=https://github.com/user-attachments/assets/7ba6b3a2-f421-4bef-9a8c-3d22ceb2b359>
>
> _Note: all ciphers should be on one line separated by colons_

We can then plug our site back into the SSL test and see our score! (Might need to clear cache with a link on the website to run it again)

![image](https://github.com/user-attachments/assets/6bceb2c9-49e8-4a00-92bd-df4b68a1105a)







