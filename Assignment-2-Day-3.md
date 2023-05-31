# Securing the Application server with https
-------------------------------------------
## Generate a ssl cert and private key
```sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/owncloud.key -out /etc/apache2/ssl/owncloud.crt```

## Point to the cert and private key inside of the virtual host
Inside of ***/etc/apache2/sites-available/default-ssl.conf.*** we added the following lines: <br>
```ServerName 68.218.36.114:443``` <br>
```SSLEngine on``` <br>
```SSLCertificateFile /etc/apache2/ssl/owncloud.crt``` <br>
```SSLCertificateKeyFile /etc/apache2/ssl/owncloud.key``` <br>

## Activate the virtual host
```sudo a2ensite default-ssl```

## Restart Apache
```sudo service apache2 restart```

## Results
![](https://cdn.discordapp.com/attachments/772573749512765510/1113310511954657290/image.png)