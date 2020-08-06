## START XREPO PLATFORM 

To start the Xrepo platform, is necessary to the following steps must be performed :

1.	Enter the azure portal through the url [https://portal.azure.com/](https://portal.azure.com/) , with the university email. <br/> The account administrator must give you access to the xrepo project resource group.

<img src="images/init_login.PNG" >

2. Search for the Virtual Machines service and enter.
3. Start servers.

	a.	Application Server (xrepoapp)
	b.	HDFS Server (xrhdfsserver1).
	c.	Data Base server (xrmongoserver1).
	
	a.	Start the Database server (xrmongoserver1)<br>
	b.	Start the HDFS server (xrhdfsserver1).<br>
	c.	Start the Application server (xrepoapp).

To start each server you can click on the three points at the end of each row for each server, this displays a drop-down menu with various options, select the option to start.

<img src="images/init_machineStart.PNG" >

The other option is to click on the server name, which displays the server detail, where you can press click on the "Start" option likes it appears in the image below.

<img src="images/init_machineStart2.PNG" >

Note that initialization should be to done in the suggested order, in addition to waiting 2 minutes between start up each server, this is to give enough time to start all services when powering on the machine. Otherwise, it may exists problems when running the platform because not required services started.

4.	Verify Access

After starting the servers you must verify that the application is at started by entering the url [http://xrepo.westus2.cloudapp.azure.com:8080](http://xrepo.westus2.cloudapp.azure.com:8080) .

<img src="images/init_inicio.PNG" >

If you can't see the home screen, wait 2 minutes and press F5 again to update. This server can take a little longer than the other servers.<br>
Additionally, login must be started to know if there is communication with the database server, the site administrator gives the credentials.

<img src="images/init_loginXrepo.PNG" >

## STOP XREPO PLATFORM 

To stop the servers and avoid errors, the shutdown process must be performed in the following order.

	a.	Application Server (xrepoapp)
	b.	HDFS Server (xrhdfsserver1).
	c.	Data Base server (xrmongoserver1).
	
To stop the servers, you only have to select the Stop option, which is located in the same places where the "Start" option is.
