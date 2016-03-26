> [Wiki](Home) ▸ **[[运维]]** ▸ **LAMP**

1. To ensure that all of your software packages are up to date
```
sudo yum update -y
```

2. install the Apache web server, MySQL, and PHP software packages
```
sudo yum install -y httpd24 php56 mysql55-server php56-mysqlnd
```
3. start the Apache web server
```
sudo service httpd start
```
4. use the `chkconfig` command to configure the Apache web server to start at each system boot
```
sudo chkconfig httpd on
```
The chkconfig command does not provide any confirmation message when you successfully enable a service. You can verify that httpd is on by running the following command:
```
chkconfig --list httpd
```
Here, httpd is on in runlevels 2, 3, 4, and 5 (which is what you want to see)

5. Apache httpd serves files that are kept in a directory called the Apache document root. The document root is /var/www/html, which is owned by root by default
```
ls -l /var/www
drwxr-xr-x 2 root root 4096 Jul 12 01:00 cgi-bin
drwxr-xr-x 3 root root 4096 Aug  7 00:02 error
drwxr-xr-x 2 root root 4096 Jan  6  2012 html
drwxr-xr-x 3 root root 4096 Aug  7 00:02 icons
```
6. to allow a new user(not the root user) to manipulate files in Apache document root

**To set file permissions**
1. Add the www group to your instance.
```
sudo groupadd www
```

2. hhh
3. hehehe




