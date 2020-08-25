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

<img src="images/postmanResponse.png" width="450">