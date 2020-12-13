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

`sudo nginx -t` Check if your nginx config is valid 

`sudo fuser -k <port-number>/tcp`    Ex: sudo fsuer -k 80/tcp   checking ports: 

`sudo netstat -plant | grep 80`


Using port **8080** for now: https://serverfault.com/questions/566317/nginx-no-permission-to-bind-port-8090-but-it-binds-to-80-and-8080


Looks like how to set up the webserver: https://medium.com/@jgefroh/a-guide-to-using-nginx-for-static-websites-d96a9d034940

https://www.w3schools.com/html/html_intro.asp