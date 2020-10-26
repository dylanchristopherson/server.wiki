### **nginx**

**Installation**

```
dnf install nginx`
systemctl enable nginx.service
systemctl start nginx.service
```

**Configuration files**

```
/etc/nginx/nginx.conf
/etc/nginx/nginx.conf.default
```

Reloading file

```
systemctl restart nginx
```

`sudo nginx -t` nginx config test

`sudo fuser -k <port-number>/tcp`    Ex: sudo fsuer -k 80/tcp   checking ports: 

`sudo netstat -plant | grep 80`








### **HTTP**

After making any changes to your server configuration, execute the following command:

    $ apachectl reload

Other stuff

    $ dnf install httpd -y

    $ systemctl start httpd.service

Config file

    $ /etc/httpd/conf/httpd.conf

Change the default port

    $ vim /etc/httpd/conf/httpd.conf
    $ sudo systemctl restart httpd

https://docs.fedoraproject.org/en-US/quick-docs/getting-started-with-apache-http-server/

Look into TSL/SSL support
