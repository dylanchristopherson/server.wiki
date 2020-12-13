Nextcloud stuff

https://fedoraproject.org/wiki/Nextcloud

Lets Encrypt - cert bot

`sudo certbot -v`

## MariaDB

    dnf install mariadb-server
    
    systemctl enable --now mariadb
   
    mysql-secure-installation

    mysql -u root -p

    CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';

    CREATE DATABASE IF NOT EXISTS nextcloud;

    GRANT ALL PRIVILEGES ON nextcloud.* TO 'username'@'localhost' IDENTIFIED BY 'password';

    FLUSH PRIVILEGES;

    quit

## NextCloud

https://192.168.1.15/nextcloud/index.php