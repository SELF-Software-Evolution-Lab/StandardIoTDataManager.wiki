Xrepo can execute Map Reduce algorithms written in Python, the user can write the algorithm in the create or update view. the following must be true for the algorithm to run properly
* The script written on the user interface must start with the declaration of the interpreter the user want to use, like so:
```
#!/usr/bin/env python3.6
```
* the script must use the STDIO facilities to read and output data from the mapper and reducers.
* the system does not provide any validation, is up to the user to test their algorithms.
> a useful way to test the mapper and reducer is piping the input and output of the scripts, i.e
```
echo "foo foo quux labs foo bar quux" | ./mapper.py | .reducer.py
```
Xrepo is configured to run the algorithm for every file associated to the sampling associated to the laboratory and generate a result file for each input. for better performance consider using large files instead of many little ones.

## execution task
The execution of the algorithm task is similar to the search functionality, but here we add the previous step of creating and placing in the HDFS server the .py executable files when the algorithm is created or updated, as shown in the following figure:
[[images/algoFlow.png]]
After the files are placed on the Hadoop server, the user can execute the Map reduce task.