By accessing the XRepo API provided by JHipster, it is possible to get an authentication token and upload files by using API development environments, such as JMeter or Postman. This tutorial shows the specific steps for using Postman, but they should also apply for any API environment.

## Installing Postman

The Postman environment can be downloaded from their [[official page|https://www.postman.com/downloads/]]. Once it is downloaded and installed you can either create an account, use an existing account, or use the software without an account:

<img src="images/postmanInstall.png" width="450">

## API requests

To interface with XRepo though the API, two types of requests are necessary: **authentication** and **sample file uploads**. To create an API request in Postman, click the **New +** button, then select the **Request** option; after this, simply give the request a name that you can easily identify.

<img src="images/postmanRequest.png" width="450">

### API authentication

You must first obtain an *authentication token*. For this, select the "POST" option in the Postman request window, and write the following address in the URL bar:

```
http://xrepo.westus2.cloudapp.azure.com:8080/api/authenticate
```

Then, under the **Body** tab, choose the **raw** option, the "JSON" message type, and write the following code:

```
{
    "username": user,
    "password": pass,
    "rememberMe": false
}
```

Replacing *user* and *pass* with your XRepo username and password, enclosed in quotes. Your window should now look like this:

<img src="images/postmanAuth.png" width="450">

After you click the **Run** button, XRepo will respond with an alphanumeric string. This is your authentication token, and you will need it to send sample files.

<img src="images/postmanToken.png" width="450">

### API sample upload

To upload a sample file, you must first create a Sampling as shown in the [[How to create samples]] page. You will later require the Sampling ID.

To upload a sample, once again create a new Request, and set it to "POST". Then, write the following address in the URL bar:

```
http://xrepo.westus2.cloudapp.azure.com:8080/api/samples-files-2
```

On the Authorization tab, select the **Bearer Token** type, and copy the authentication token string in the token bar. *Remember to paste the token without quotation marks*.

<img src="images/postmanSampleAuth.png" width="450">

Go to the Body tab next, and this time select the **form-data** option. This will allow you to send multiple parameters to XRepo. The first parameter must be called "samplingId", and its value should be the appropiate Sampling ID from the target XRepo sampling.

The second must be called "file", and its type must be changed from *Text* to *File*. The value column will show a "Select Files" button; click it and select a csv file that follows the standard [[XRepo files format|Create samples via File]]. After doing so, click on the Send button to send the file.

<img src="images/postmanSampleSend.png" width="450">
