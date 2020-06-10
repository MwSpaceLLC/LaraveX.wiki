### MySQL login is very simple!
Mysql save the memory of your pc. U can connect and work with sql only under Main Process run.

##### First u must start the main LaraveX Dev Server:
![image](https://user-images.githubusercontent.com/29952045/84212713-deff4180-aabe-11ea-8f31-c5e6bd1d670d.png)

##### Good! Jump in toanother terminal and login as root:
```mysql
mysql -u root
```
![image](https://user-images.githubusercontent.com/29952045/84211654-1d473180-aabc-11ea-8d21-9a7f2d101084.png)

##### Fine Guys, now let's create the new database and list all:
```mysql
show databases;
```
![image](https://user-images.githubusercontent.com/29952045/84211937-d7d73400-aabc-11ea-951d-c83d6df5e8f3.png)

##### Fine! Start to create new database:
```mysql
create database awesome; show databases;
```
![image](https://user-images.githubusercontent.com/29952045/84212843-3d2c2480-aabf-11ea-99fa-5e7a4c964d5c.png)

##### Try to connect a php7 Appllication as root (empty pass):
![image](https://user-images.githubusercontent.com/29952045/84212274-ab6fe780-aabd-11ea-8788-22c8832d030e.png)

##### Amazing! now, list the database content and go in to the deep:
```mysql
use awesome; show tables; describe users;
```
![image](https://user-images.githubusercontent.com/29952045/84212600-934c9800-aabe-11ea-9020-38e33e9b057c.png)