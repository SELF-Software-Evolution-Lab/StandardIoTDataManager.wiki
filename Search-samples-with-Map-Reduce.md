Xrepo is configured to execute Map reduce jobs using remote ssh execution on the hdfs server. the process is shown on the following figure:

[[/images/searchFlow.png]]

Xrepo has a local sh scripts that receives parameters from the app runtime and executes a remote ssh script located on the HDFS server. Xrepo run this script sending the date range parameters and then a script on the HDFS server take this date parameters and builds the map reduce streaming command. this command routes the parameters to the reducer python script and runs the map reduce task. data is stored on a file hierarchy on the HDFS volume and it can be queried using the NFS gateway.