Xrepo is configured to execute Map reduce jobs using remote ssh execution on the hdfs server. the process is shown on the following figure:

[[/images/searchFlow.png]]

Xrepo has a local sh scripts that receives parameters from the app runtime and executes a remote ssh script located on the HDFS server. Xrepo run this script sending the date range parameters and then a script on the HDFS server take this date parameters and builds the map reduce streaming command. this command routes the parameters to the reducer python script and runs the map reduce task. data is stored on a file hierarchy on the HDFS volume and it can be queried using the NFS gateway.
## Searching for sampling candidates.
The user interface allows the user to search for target system, tags and operative range. On the Big Data implementation, these parameters will select the samplings that satisfy those conditions. this search is implemented using specific mongoDB criteria API functions like elemMatch. you can find this implementation on the `/src/main/java/co/edu/uniandes/xrepo/service/dto/SampleSearchParametersDTO.java` file