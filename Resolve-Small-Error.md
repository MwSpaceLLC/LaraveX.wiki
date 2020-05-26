### _!! IMPORTANT !! For this version, server must run as operator shell. If u are under development, please not close running shell with LaraveX process._
***
#### Some time, your pc has many problem with manage all process. Read this page for manage some problem error by server running and other LaraveX components

#### 1) 502 Bad Gateway

![image](https://user-images.githubusercontent.com/29952045/82957588-a423e680-9fb3-11ea-8014-b1dfbc057a7f.png)

This error some time is caused when php compiler not share the file with nginx proxy.

To see all services status u can simply type as follow : `laravex status`

![image](https://user-images.githubusercontent.com/29952045/82957692-ee0ccc80-9fb3-11ea-9c25-160b7cf5043d.png)

If u want to try fix,  type `laravex fresh` to reload all system process: 

![image](https://user-images.githubusercontent.com/29952045/82957803-30cea480-9fb4-11ea-9477-3f497550f18c.png)

