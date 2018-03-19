So this page will show you how to install a Zabbix agent on a Windows OS and send the information to the Zabbix server. I'll note problems that pop up.

First thing you have to do is download the precompiled agent from the Zabbix site https://www.zabbix.com/download_agents on the windows computer you want to manage. 
The one we are installing is the windows agent which should be the first one on the list if not it should be labeled Windows (All) under OS

Once you downloaded the Agent extract the zip files from it. I moved that extracted folder to C:\ since we will be doing some CMD commands. Next we need to edit the zabbix_agentd.win.conf file so that it will communicate with the server. I used Notepad++ to exit the file but you can use any text editor you feel comfortable with.

In the file these are the this I've changed:
* Under Passive checks related  
  * Server=(IP address of your zabbix server)  
* Under Active checks related  
  * ServerActive=(IP address of your zabbix server)

That's it! If you want to know more about the other Parameters you can head here https://www.zabbix.com/documentation/3.4/manual/appendix/config/zabbix_agentd

Once you have configured your conf file we need to install the service onto the server. Here is where we will open CMD as Administrator. We will be using the files zabbix_agentd.exe and zabbix_agentd.win.conf the file you configured. Since I moved my folder that I extracted earlier into C:\ it would be easier to find and type the commands.

This is the command I used to install the zabbix service and file. If you want to make it easier you could rename the extracted zip file.

C:\> C:\zabbix_agents_3.4.6.win\bin\win54\zabbix_agentd.exe -c C:\zabbix_agents_3.4.6.win\conf\zabbix_agentd.win.conf -i

Once that is done you should get a message saying Zabbix agent successfully installed. If you go and check your zabbix server
