Once samples are uploaded to XRepo and a [[Laboratory|Laboratory functionality]] is created, subsets may be generated for said laboratory through MapReduce algorithms. These subsets can later be ((shared)) to other users. Any given subset can be classified as TRAINING or as VALIDATION, depending on the purpose it will serve. Please note that one laboratory can only contain one TRAINING and one VALIDATION set.

## Writing a MapReduce algorithm

To write a MapReduce algorithm, select the *Algorithms* option under the *Entities* menu. This will display all existing algorithms, and give the ability to run them. Select the **Create new Algorithm** option.

<img src="images/menuEntitiesAlgorithm.png" height="320">  
<img src="images/createAlgorithm.png" height="320">

On this new screen, first give an identifying name and (optionally) a description to the new algorithm. Then write the python code for the Map and Reduce operations following the guidelines shown [[here|Map Reduce algorithm execution]] and [[here|Map Reduce with Python]].

A basic example of some algorithms can be found here. Here, 70% of a sample is assigned to the current subset.

### Map algorithm
```
#!/usr/bin/env python3.6

import sys
import random

for line in sys.stdin:
    line = line.strip()
    rnumber = random.randint(0, 100)
    print(f'{line}\t{rnumber}')
```
### Reduce algorithm
```
#!/usr/bin/env python3.6

from operator import itemgetter
import sys
import random

#selects random data from the dataset
cutoff = 70

for line in sys.stdin:
    line = line.strip()
    data, rnumber= line.split('\t', 1)
    if int(rnumber) < cutoff:
        print(data)
```

After that, you must indicate whether this algorithm will create a TRAINING or VALIDATION subset, and specify an associated Laboratory from which the sampling will be queried.

Once you select the **Save** option, the algorithm will be created.

## Executing a MapReduce algorithm

An existing algorithm can be run from the *Algorithms* page by clicking on the **Run** button. Running an algorithm of the TRAINING or VALIDATION kind to create a laboratory subset will overwrite any pre-existing subset of the same kind.

<img src="images/runAlgorithm.png" width="450">

It's possible to observe the progress of execution by going to the *Batch Tasks* option under the *Entities* menu. This page will also show if any errors are encountered during execution.

<img src="images/menuEntitiesBatch.png" height="320">
<img src="images/batchAlgorithm.png" height="320">

Once an algorithm executes correctly, the user can verify the resulting subset. To do this, go to the *Sub Set* option under *Entities*, and click the **View** button next to the created subset. This page shows the file locations in the XRepo file system.

<img src="images/urlAlgorithm.png" width="450">

## Downloading and sharing a Subset

Once a subset is created, it can be downloaded and shared by going to the *Laboratory* page in the *Entities* menu. Here, select the laboratory to which the algorithm was associated and click on the **Edit** button.

<img src="images/menuEntitiesLaboratory.png" height="320">
<img src="images/editLaboratory.png" height="320">

Here, change the **Share Valid Thru** (1) to the date where the download and share link will expire. If this date has passed, downloading and sharing will not be available.

<img src="images/shareLaboratory.png" width="450">

To obtain the full share url, simply copy the laboratory's **Share Url** (2) and append it to the XRepo URL as follows:

```
Share Url = /laboratory/5ed18899ae24a36a1f964bd7/share
Full URL, after appending = http://xrepo.westus2.cloudapp.azure.com:8080/#/laboratory/5ed18899ae24a36a1f964bd7/share
```

This full URL can be shared to other users of XRepo. Once you or another user clicks the link, a download page will appear; click each of the shown links to download the files in the laboratory subset.

<img src="images/downloadLaboratory.png" width="450">