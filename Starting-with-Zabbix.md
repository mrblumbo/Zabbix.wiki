# Downloading & Installing Zabbix

https://www.zabbix.com/index

Pretty much I will be installing Zabbix using the terminal commands on Ubuntu 16.04. I will also list any problems that I come by during this installation. 

So I don't have to keep entering the password

#`sudo su`

Installs the Repository with MySQL DB

#`wget http://repo.zabbix.com/zabbix/3.4/ubuntu/pool/main/z/zabbix-release/zabbix-release_3.4-1+xenial_all.deb`  
#`dpkg -i zabbix-release_3.4-1+xenial_all.deb`  
#`apt update`

I usually run this as well

#`apt upgrade -y`

Installs Zabbix server, front end, and agent  
#`apt install zabbix-server-mysql zabbix-frontend-php zabbix-agent`

Now we will create and configure our initial mysql database   
#`mysql -uroot -p`  
#`'password' - password for ubuntu`  
`mysql> create database zabbix character set utf8 collate utf8_bin;`  
`mysql> grant all privileges on zabbix.* to zabbix@localhost identified by 'password(create your own for your db)';`  
`mysql> quit;`      

#`zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix`  
It will prompted you to enter the password you created for your db  

Now we will configure you database for our Zabbix server. In the zabbix instructions its listed that you use `vi` to edit the config file but I used `nano` instead. You can use whatever text editor you want.  
#`nano /etc/zabbix/zabbix_server.conf`  
DBHost=localhost  
DBName=zabbix  
DBUser=zabbix  
DBPassword=password

Now we will start up the Zabbix server and agent processes.  
#`systemctl start zabbix-server zabbix-agent httpd`  
#`systemctl enable zabbix-server zabbix-agent httpd`  

This is the part where I ran into some problems. For some reason when you run this command it shows up that httpd.services failed to start and isn't found. The fix for this is to restart a service.  
#`service apache2 restart`  

Before you get into the frontend of the zabbix server you need to configure the zabbix.conf file. On the zabbix page it says that the zabbix.conf file is located in /etc/httpd/conf.d/zabbix.conf but there is no httpd installed on the server. So what I did was I went in to terminal and ran this.  
#`cd /etc`  
#`find . -name "zabbix.conf"`  

My output for that was ./apache2/conf-enable/zabbix.conf and ./apache2/conf-available/zabbix.conf  
You can configure one of them and I'm assuming that the other will change. I checked both with `nano` and it changed for both.
In the config file you need to change  
#`php_value date.timezone Europe/Riga`  
to the correct timezone. I used this site to find mine https://secure.php.net/manual/en/timezones.php  

Then when you open up firefox on ubuntu and in the url http://localhost/zabbix or ipaddress/zabbix you should be brought to a welcome screen.

