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

Once that is done you should get a message saying Zabbix agent successfully installed. If you go and check your zabbix server and check the Host you have made, under avaliability ZBX should be green if it is red that means it still isn't able to see the agent. That's where I ran into a problem it was red.

Here is were I fixed it. We need to configure windows firewall. On your windows open up Windows Firewall with Advance Security. You can just press the windows button and type firewall and it should show up. We will configure the Inbound Rule first.

* Right Click Inbound Rule
 * Click New Rule
  * Rule Type: Port
  * Protocol and Ports: TCP 10050 (if you changed the port on the host you made on the zabbix server use that port instead)
  * Action: Allow the connection
  * Profile: Default (Change if needed)
  * Name: Zabbix Agent

Now to Configure the Outbound Rule.

* Right Click Outbound Rule
 * Click New Rule
  * Rule Type: Port
  * Protocol and Ports: UDP 10050 (if you changed the port on the host you made on the zabbix server use that port instead)
  * Action: Allow the connection
  * Profile: Default (Change if needed)
  * Name: Zabbix Agent

Now since we finished creating our firewall rules we need to start the zabbix service on windows. Click on the start menu and type services.msc and open up Services. Scroll all the way to to the bottom till you see Zabbix Agent. Click on Zabbix Agent and click on start. Once that start check on your zabbix server to see if ZBX turned green. If it is you can start making your screen and see your data. 

Have fun with your Zabbix server!