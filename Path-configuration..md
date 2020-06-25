On the configuration files located on the `/src/main/resources/config/` folder you must set the correct paths where the system will find all the files, i.e:

```
# application:
xrepo:
    report-generation-location: /var/hdfs/user/andes/search-result
    samples-files-location: /var/hdfs/user/andes/input-samples
    remove-prefix-hdfs: /var/hdfs
    temp-algorithm-files-location: ./build/temp-algorithm
    algorithm-hdfs-location: /home/hadoop/xrepo/algorithms/
    mr-results-hdfs-location: /user/andes/algorithm-result
    batch-tasks-checker-frequency: 30000
```
* `report-generation-location` is where the system will place the search reports, these are CSV files reporting the results of sample search.
* `samples-files-location` is the location on HDFS where the samples are uploaded.
* `remove-prefix-hdfs` is the local mount point of the HDFS NFS Gateway. is named remove because you must remove this prefix to get the true location on files on HDFS.
* on `temp-algorithm-files-location` the system will place the python files before sending them using scp.
* `algorithm-hdfs-location` is the location on the Hadoop server where algorithm are located.
> please note that this is a file system location.
* `mr-results-hdfs-location` will locate the results of any map reduce executions.