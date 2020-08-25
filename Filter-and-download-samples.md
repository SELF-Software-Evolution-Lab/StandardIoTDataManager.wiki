Filtering and downloading samples are very important tasks and Xrepo provides a simple but wide way to do so considering the different layers of information that a sample can attach.

## Filter samples

When filtering samples, different filtering parameters are available to the user:

### Target system

The most relevant feature used for filtering samples is the *Target System*. Select a *Target System* of one of the sets of samples available in Xrepo as follows:

<img src="images/searchTargetSystem.png" width="450">

### Date range

Every sample’s nomenclature contains the sensing date feature. This attribute can be used for filtering the whole data set. Adding a specific date range to a new filtering process must be done as follows:

<img src="images/searchDate.png" width="600">

### Other features

XRepo can also filter samplings depending on their *Failure mode tag*, the *physical sensors*, and the *operative conditions* associated. These should also be specified on this search page:

<img src="images/searchAllFields.png" width="500">

## Executing a search

Once all the desired filter items have been defined, the next step in the filtering operation consists in clicking the **Search** button. To then follow the progress of this search either click on the **report progress** link, or click on the **Download Search Reports**. The former will show the progress of this specific search, while the latter will show the progress of all current and past searches.

<img src="images/searchButton.png" width="250">
<br>
<img src="images/searchProgress.png" width="500">

## Obtaining a download link

Once a search has been completed, click on **Download Search Reports** and then on the **Completed** link in the Status column; this will download a *.csv* file that contains the final download URL for the filtered samples.

<img src="images/searchDownload.png" width="450">
<br>
<img src="images/searchLinks.png" width="700">

Once the download URL has been identified, it must be appended to the XRepo URL in order to obtain a new link.

*Search URL =* **api/batch-tasks/search-reports/hdfsfile/5f0239dd990c2451d75a32c4_1594648939907.csv/20-07-13/14-10-04-116000000**

*Full URL, after appending =*  
xrepo.westus2.cloudapp.azure.com:8080<b>/api/batch-tasks/search-reports/hdfsfile/5f0239dd990c2451d75a32c4_1594648939907.csv/20-07-13/14-10-04-116000000</b>

Note: make sure to *not include* the # symbol from the XRepo URL.

Later, this new link can be written on the URL of any web browser to download the files. A new page will be opened and so it will be possible to download all filtered samples.