March 17, 2022
Deploying on Vultr
Connect to Vultr instance by ssh
1.
First connect to Vultr website
2.
Add your ssh key to Vultr
3.
Get the address and password of the instance (current: 45.77.173.91, pwd ...)
4.
Open a local terminal (you can also use theirs) and enter ssh@45.77.173.91
5.
Enter the password from 3) You are now connected to the instance.
Static website deployment
We use Nginx to deploy the website, and Certbot to manage the certificates. We used 
snap to install it and the main difficulty is the Nginx folder not being placed where it 
usually does. It is in /www/server/nginx/conf/nginx.conf while the specific confs are in /
www/server/panel/vhost/nginx/
1.
Go/create to the website folder
2.
(optional) Clone the website git repository
3.
If Jekyll just run the commands in the README folder : jekyll build; jekyll serve --
detach. You just run the server
4.
To deploy with Nginx for a specific domain name you can just create a 
your.domain.conf file in /www/server/panel/vhost/nginx/ with these parameters for 
example: server{ server_name your.domain; location / { proxy_pass 
http://localhost:4000; } }
5.
Run Certbot for the certificates with the special parameter nginx-server-root!! and 
answer the questions: sudo certbot --nginx --nginx-server-root /www/
server/nginx/conf
6.
When done, you can run systemctl status nginx.service
7.
Go to your browser and enter your url.