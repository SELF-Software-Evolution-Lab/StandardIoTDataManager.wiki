Xrepo uses Hadoop as its big data repository. samples data files are stored on the HDFS to provide analysis functionality.
## Azure intraestructure
Hadoop is installed on a azure Standard D2 v2 VM with Ubuntu 18.04 LTS. 
## Hadoop Overview.
We are running Hadoop 3.1.3 on a pseudo distributed node configuration and using YARN as task manager and using the OpenJDK JAVA 8 JVM and SDK.
> Hadoop is certified to run on Java 8. using a Java runtime above 8 will result in loss of functionality.
## Java configuration
Hadoop expects some environment variables to be configured and pointed to the correct runtime version. On Ubuntu you can check the folder `/etc/profile.d` for a file similar to jdk.sh and point its contents to the correct java runtime, like so:
```
export J2SDKDIR=/usr/lib/jvm/java-8-openjdk-amd64
export J2REDIR=/usr/lib/jvm/java-8-openjdk-amd64
export PATH=$PATH:/usr/lib/jvm/java-8-openjdk-amd64/bin:/usr/lib/jvm/java-8-openjdk-amd64/db/bin
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export DERBY_HOME=/usr/lib/jvm/java-8-openjdk-amd64/db
```
> If the file does not exist you should create it, all the scripts on `/etc/profile.d` are run at startup so its a nice place to configure startup scripts.
## Data disk
The HDFS is installed on a attached data disk to give it independence from the OS data. the drive is mounted on  `/drives/hdfs/dfs/`. its mandatory that the user running hadoop have write / read access on the disk.
## Hadoop configuration.
To use the HDFS a hadoop user is configured to access the server using Private keys pairs. then the software is installed on `/home/hadoop/hadoop`. Hadoop expects a group of environment variables to be configured referencing the location of Hadoop Bin files. here you must check for/create a hadoop.sh file on `/etc/profile.d` with the following content:
```
export HADOOP_HOME=/home/hadoop/hadoop
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
```
> You can apply changes to profile.d without restarting with the following command: `source ~/.bashrc` and view the environment with `printenv`.
### Java configuration
Again, you must tell the Hadoop bin where to locate the Java runtime. To do so, modify the following file: `$HADOOP_HOME/etc/hadoop/hadoop-env.sh` and add or update the following line:
`export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64`.
### system and yarn configuration
Hadoop configuration files are located on `$HADOOP_HOME/etc/hadoop/`. you can review all the configuration options on [Hadoop hdfs defaults](https://hadoop.apache.org/docs/r3.1.3/hadoop-project-dist/hadoop-hdfs/hdfs-default.xml). here is a list of the configured options:
File: hdfs-site.xml
|     Property                       |     Value                                    |
|------------------------------------|----------------------------------------------|
|     dfs.replication                |     1                                        |
|     dfs.datanode.data.dir          |     file:///drives/hdfs/dfs/data             |
|     dfs.namenode.name.dir          |     file:///drives/hdfs/dfs/name             |
|     dfs.namenode.checkpoint.dir    |     file:///drives/hdfs/dfs/namesecondary    |

File mapred-site.xml
|     Property                           |     Value                                                                                            |
|----------------------------------------|------------------------------------------------------------------------------------------------------|
|     mapreduce.framework.name           |     yarn                                                                                             |
|     mapreduce.application.classpath    |     $HADOOP_MAPRED_HOME/share/hadoop/mapreduce/*:$HADOOP_MAPRED_HOME/share/hadoop/mapreduce/lib/*    |

File yarn-site.xml
|     Property                          |     Value                                                                                                                            |
|---------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
|     yarn.nodemanager.aux-services     |     mapreduce_shuffle                                                                                                                |
|     yarn.nodemanager.env-whitelist    |     JAVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR, CLASSPATH_PREPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_MAPRED_HOME    |
> properties must be configured using the following format:
```
<property>
  <name>fs.default.name</name>
    <value>hdfs://localhost:9000</value>
</property>
```
After the configuration is completed you can format the DFS and start using Hadoop

## Hadoop service
This is not documented by hadoop, and hadoop does not provide a direct way to start hadoop with the server, instead we are using systemd to automate the hadoop cluster initialization. this requires the correct configuration of environment variables at startup as discussed previously.
The cluster startup script is located at `/home/hadoop/hadoop-service.sh`. Do not delete this script. what it does is fundamentally start and stop the dfs and yarn services as follows:
```
#!/bin/bash

start() {
    source "/etc/profile.d/hadoop.sh"
    
    start-dfs.sh
    start-yarn.sh
}

stop() {
    source "/etc/profile.d/hadoop.sh"

    stop-yarn.sh
    stop-dfs.sh
}

case $1 in
    start|stop) "$1" ;;
esac

exit 0
```
This script is then associated to a systemd service called HDFS, and can be started and stopped using the usual systend commands like `sudo systemctl start HDFS` or `sudo systemctl enable HDFS.service`. the service must be enabled so it starts with the server.
