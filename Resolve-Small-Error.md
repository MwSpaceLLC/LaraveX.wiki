### _!! IMPORTANT !! For this version, server must run as operator shell. If u are under development, please not close running shell with LaraveX process._
***
#### Some time, your pc has many problem with manage all process. Read this page for manage some problem error by server running and other LaraveX components

### 1) 502 Bad Gateway

![image](https://user-images.githubusercontent.com/29952045/82957588-a423e680-9fb3-11ea-8014-b1dfbc057a7f.png)

This error some time is caused when php compiler not share the file with nginx proxy.

To see all services status u can simply type as follow : `laravex status`

![image](https://user-images.githubusercontent.com/29952045/82957692-ee0ccc80-9fb3-11ea-9c25-160b7cf5043d.png)

If u want to try fix,  type `laravex fresh` to reload all system process: 

![image](https://user-images.githubusercontent.com/29952045/82957803-30cea480-9fb4-11ea-9477-3f497550f18c.png)

### 2) No input file specified.

![image](https://user-images.githubusercontent.com/29952045/83025146-2e5d6080-a02f-11ea-8968-8fb6f46c70a0.png)

Is possible to have this errors when Nginx proxy not found project dir correctly (wrong dir in LaraveX.ini).

Remember to link correctly project, below wrong dir for project zohan.io: 

![image](https://user-images.githubusercontent.com/29952045/83026482-9613ab80-a02f-11ea-9ee3-6c33c11b1141.png)

In this case, this project is based on Laravel, and main folder is public, we try to re-link project:

![image](https://user-images.githubusercontent.com/29952045/83027552-86489700-a030-11ea-8831-adc50c799392.png)

After run `ADMINISTRATOR` prompt, u can navigate to dir and link & fresh: `laravex link . zohan.io` & `laravex fresh`

![image](https://user-images.githubusercontent.com/29952045/83027482-75982100-a030-11ea-9687-1296aef0bbbf.png)

### 3) Domain (or dns) is not linkable

![image](https://user-images.githubusercontent.com/29952045/83207386-61007980-a153-11ea-9937-928dbf0868ce.png)

This is generic error when your prompt not is in nginx php/html hostable project. This prevent accidental link in wrong folder

### 4) System.InvalidOperationException

![image](https://user-images.githubusercontent.com/29952045/84206748-2205e880-aab0-11ea-8bf0-cc263ebd6b30.png)

This error is probably caused by an incorrect sites in the LaraveX.ini file or nginx issue general error:

Firstm Check your LaraveX.ini file sites folder exists:
![image](https://user-images.githubusercontent.com/29952045/84206862-5a0d2b80-aab0-11ea-8a04-01fd27f9cd8b.png)

After, try to restart windows machine.

### 5) Payload Too Large

U must update php & nginx post size listener:

First, go to your LARAVEX installation: 

![image](https://user-images.githubusercontent.com/29952045/92610202-b8b49200-f2b7-11ea-8368-3b4caac21c1e.png)

Then, change in **php/php.ini.def** your php value, example:

```
post_max_size = 6G
upload_max_filesize = 4G
memory_limit = 8G
```

Now, update NGINX server parameter **nginx/conf/nginx.conf** example:

```
  client_max_body_size 1024M;
```

Perfect! u must reboot your LARAVEX server to reload new parameter!