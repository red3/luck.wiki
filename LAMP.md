> [Wiki](Home) ▸ **[[运维]]** ▸ **LAMP**

Quick jump:

* [Install LAMP](#install-lamp)
* [Config Apache](#config-apache)
* [Config Iptables](#config-iptables)
* [To test LAMP web server](#to-test-lamp-web-server)
* [To Secure The MySQL Server](#to-secure-the-mysql-server)
* [Install phpMyAdmin](#install-phpmyadmin)
* [Related-topic](#related-topic)


## [install-lamp](InstallLamp)

* To ensure that all of your software packages are up to date
```
sudo yum update -y
```

* install the Apache web server, MySQL, and PHP software packages on the CentOS
``` bash
sudo yum install -y httpd php mysql-server php-mysql
# while on the other platform you may need:
# sudo yum install -y httpd24 php56 mysql55-server php56-mysqlnd
```
* start the Apache web server
```
sudo service httpd start
```
* use the `chkconfig` command to configure the Apache web server to start at each system boot
```
sudo chkconfig httpd on
# The chkconfig command does not provide any confirmation message when you successfully enable a service. You can verify that httpd is on by running the following command:
chkconfig --list httpd
# Here, httpd is on in runlevels 2, 3, 4, and 5 (which is what you want to see)
```

* Apache httpd serves files that are kept in a directory called the Apache document root. The document root is /var/www/html, which is owned by root by default
```
ls -l /var/www
drwxr-xr-x 2 root root 4096 Jul 12 01:00 cgi-bin
drwxr-xr-x 3 root root 4096 Aug  7 00:02 error
drwxr-xr-x 2 root root 4096 Jan  6  2012 html
drwxr-xr-x 3 root root 4096 Aug  7 00:02 icons
```

## [config-apache](Config-Apache)

### to allow a new user(not the root user) to manipulate files in Apache document root

* Add the www group to your instance.
```
sudo groupadd www
```

* add a user (in this case, test) to the www group
```
sudo usermod -a -G www test
# you can also use `groups` command to verfiy the membership
```
* change the group ownership of /var/www and its contents to the www group.
```
sudo chown -R root:www /var/www
```
* change the directory permissions of /var/www and its subdirectories to add group write permissions and to set the group ID on future subdirectories.
```
sudo chmod 2775 /var/www
find /var/www -type d -exec sudo chmod 2775 {} \;
```
* recursively change the file permissions of /var/www and its subdirectories to add group write permissions
```
find /var/www -type f -exec sudo chmod 0664 {} \;
```

Now the new user (and any future members of the www group) can add, delete, and edit files in the Apache document root. Now you are ready to add content, such as a static website or a PHP application.

## config-iptables

You cannot check if Apache is running properly by visiting the IP address of your VPS from your browser, as the firewall will block your visit by default(may be).

So, if it is, open port 80 to make your web server accessible:
```
/sbin/iptables -I INPUT -p tcp --dport 80 -j ACCEPT
/etc/rc.d/init.d/iptables save
```

You need to open port 80 to make your web server accessible:
## to-test-lamp-web-server

If your server is installed and running, and your file permissions are set correctly, your ec2-user account should be able to create a simple PHP file in the /var/www/html directory that will be available from the Internet.

* Create a simple PHP file in the Apache document root.
```
echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php
```
* In a web browser, enter the URL of the file you just created. This URL is the public DNS address of your instance followed by a forward slash and the file name. For example:
```
http://my.public.dns.amazonaws.com/phpinfo.php
```
* Delete the phpinfo.php file. Although this can be useful information to you, it should not be broadcast to the Internet for security reasons
```
rm /var/www/html/phpinfo.php
```

## to-secure-the-mysql-server

* Start the MySQL server
```
sudo service mysqld start
```
* Run mysql_secure_installation
```
/usr/bin/mysql_secure_installation
# where on the other platform you may need:
# sudo mysql_secure_installation
```
* (Optional) Stop the MySQL server if you do not plan to use it right away. You can restart the server when you need it again.
```
sudo service mysqld stop
```
* (Optional) If you want the MySQL server to start at every boot, enter the following command.
```
sudo chkconfig mysqld on
```

## install-phpmyadmin

phpMyAdmin is a web-based database management tool that you can use to view and edit the MySQL databases on your VPS. Follow the steps below to install and configure phpMyAdmin on your Linux instance.

* Enable the Extra Packages for Enterprise Linux (EPEL) repository from the Fedora project on your instance
```
sudo yum-config-manager --enable epel
```
* Install the phpMyAdmin package
```
sudo yum install -y phpMyAdmin
```
* Find your local IP address by visiting a service such as whatismyip.com.
* Edit the /etc/httpd/conf.d/phpMyAdmin.conf file and replace the server IP address (127.0.0.1) with your local IP address with the following command, replacing your_ip_address with the local IP address you identified in the previous step
```
sudo sed -i -e 's/127.0.0.1/your_ip_address/g' /etc/httpd/conf.d/phpMyAdmin.conf
```
* Restart the Apache web server to pick up the new configuration.
```
sudo service httpd restart
```
* In a web browser, enter the URL of your phpMyAdmin installation. This URL is the public DNS address of your instance followed by a forward slash and phpmyadmin. For example:
```
http://my.public.ip.com/phpmyadmin
```

## related-topic

For more information about the commands and software used in this topic, go to the following web pages:

* Apache web server: http://httpd.apache.org/
* MySQL database server: http://www.mysql.com/
* PHP programming language: http://php.net/
* The chmod command: https://en.wikipedia.org/wiki/Chmod
* The chown command: https://en.wikipedia.org/wiki/Chown






