## Below defalut configuration of your LaraveX.ini file 😎

```ini
[server]
mysqld=true
php-cgi=true

[databases]
laravex=
foobar=

[passwords]
root=
foobar=

[sites]
localhost=html
foobar=c:\foo\bar
```
U can add this LaraveX.ini in the MAIN FOLDER with the LaraveX.exe like as follow:

![image](https://user-images.githubusercontent.com/29952045/82932551-e552d100-9f88-11ea-95a0-9a021342c5bf.png)

### !! IMPORTANT !! 
#### Please, not duplicate .ini key in the file or wrong the configuration directory, or the system not start correctly

### mian config listenter [server]
- This is the interface to manage listener server. U can turn on and off

### mysql auto setup [databases]
- This is the interface to manage mysql auto setup database
!! if u remove a database, Backup, Laravex run DROP TABLE

### database users [password]
- This is the interface to manage mysql user and passowrd
!! if u remove a database, Backup, Laravex run DROP USER

### nginx sites [sites]
- This is the interface to manage nginx sites
!! if u add and remove line, system auto update windows Hosts file and Nginx .conf listener

### override [server]
- This is the interface to manage laravex listener
!! if u want to DISABLE HOSTS WINDOWS MANAGER & NGINX AUTO-CONFIG, u simply add this line:

```ini

[server]
override = false

```