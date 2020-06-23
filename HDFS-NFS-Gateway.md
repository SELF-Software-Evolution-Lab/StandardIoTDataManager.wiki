The HDFS NFS Gateway is the selected method to access the HDFS file system from the Xrepo App as it provides the following advantages:
* HDFS is accessed directly through NFS, no need to install or configure APIs.
* Fits the NFS model of write once read multiple times.
* Can implement multiple routes and options to access the files, as its a filesystem location on the App.
To configure the NFS Gateway the following configurations where added to the hadoop system.

File **core-site.xml**
```
<property>
   <name>hadoop.proxyuser.root.groups</name>
   <value>*</value>
   <description>
     Set this to '*' to allow the gateway user to proxy any group.
   </description>
</property>
<property>
    <name>hadoop.proxyuser.root.hosts</name>
    <value>*</value>
    <description>
     Set this to '*' to allow requests from any hosts to be proxied.
    </description>
</property>
```
File **hdfs-site.xml**
```
<property>
    <name>dfs.namenode.accesstime.precision</name>
    <value>3600000</value>
    <description>The access time for an HDFS file is precise up to this value. The default value is 1 hour.
    Setting a value of 0 disables access times for HDFS.</description>
</property>

<property>
  <name>dfs.nfs3.dump.dir</name>
  <value>/mnt/.hdfs-nfs</value>
</property>

<property>
  <name>nfs.exports.allowed.hosts</name>
  <value>* rw</value>
</property>

<property>
  <name>nfs.metrics.percentiles.intervals</name>
  <value>100</value>
  <description>Enable the latency histograms for read, write and
     commit requests. The time unit is 100 seconds in this example.
  </description>
</property>
```
Note that we configured the dump directory to point to the temporal storage provided by Azure.

The following environment variable is required for the system to function properly:
```
HDFS_NFS3_SECURE_USER=hadoop
```
> Make sure that the proxy user and the user starting the gateway are the same. if not the service will start but clients wont be able to access the HDFS.

## Starting automatically with system.d
Hadoop does not provide a direct method to start the NFS at server startup. we used system.d to start the gateway at startup, to do so there we created a nfs_gateway service on the service, which waits for HDFS to start and then runs the Gateway proxy. the service script is the following:
```
[Unit]
Description=Hadoop NFS Gateway service
After=HDFS.service
StartLimitIntervalSec=0

[Service]
User=root
Type=simple
Restart=always
RestartSec=1
ExecStart = /home/hadoop/hadoop/bin/hdfs  nfs3

[Install]
WantedBy=multi-user.target
```
You can monitor the service using the usual systemd commands like `sudo systemctl status nfs_gateway`
## Connecting to the NFS Gateway
On Ubuntu servers you need to install `sudo apt-get install nfs-common` to be able to connect to the gateway. you can check the Gateway is up and running with the following commands `rpcinfo -p xrhdfsserver1.westus2.cloudapp.azure.com` to check the server is available and `showmount -e xrhdfsserver1.westus2.cloudapp.azure.com` to check that the mount point is visible. then you can use the usual nfs mount commands.
> Xrepo expects the nfs to be mounted on **/var/hdfs**. Xrepo will fail to function if the HDFS is mounted on another folder. if you need to change this locations you need to also change the config files on the Xrepo app.