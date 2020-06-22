# Azure Portal
Xrepo is hosted on Azure cloud, using VMs to provide Hadoop HDFS and MongoDB services. the app is hosted on APP Services through Docker Compose Image.

# MongoDB configuration
Xrepo uses MongoDB to store its model data. the database is running on a VM Standard D2 v2 using Ubuntu 18.04.4 LTS. the application is tested running on MongoDB 4.2. and was installed following the official documentation instructions found on [MongoDB installation](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) using all the defaults configurations.
You can check if the service is running with the following command:
`sudo systemctl status mongod`
> Check that the service is running and enabled, so it will automatically start with the server.

An Admin user is already created and you must always make authenticated connections to the database, to connect from another server you much first check for connectivity an then use mongoshell or another client to connect using a commando similar to the following one:
`mongo -u "User" -p  --host servername.region.cloudapp.azure.com --authenticationDatabase "admin"`
## Data Storage
The database is configured to store data on an attached disk, to give it independence from the OS data. the drive is mounted on /drives/mongodata.