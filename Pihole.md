https://github.com/pi-hole/pi-hole

IPv4: 192.168.1.125

The install log is in /etc/pihole

View the web interface at http://pi.hole/admin or http://192.168.1.1.125/admin

Your Admin Webpage login password is k80XdD-k

**Admin Page**

The admin page uses lighttpd as it's webserver. 

`/etc/lighttpd/lighttpd.conf`

-> Port 8081

Then need to open the ports in my firewall to be able to access the admin page

http://192.168.1.125:8081/admin/