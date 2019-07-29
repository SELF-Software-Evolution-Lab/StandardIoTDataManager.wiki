# Preconditions

## Configure proxy to connect to app
To be able to connect to the application either through the gui or the api rest it is necessary to do it through to proxy.

Proxy parameters:
* Address:  http://connect.virtual.uniandes.edu.co
* Port: 22

Setup in Windows 10:

[<img src="images/Proxy-w10-en.gif" width="60%" height="60%">](images/Proxy-w10-en.gif)

Setup in Linux: https://medium.com/@krish.raghuram/setting-up-proxy-in-ubuntu-95058da0b2d4

## Configure the experiment context
Samples are the lowest entities in the hierarchy level of the experiment context, they require multiple entities to exist on the Repository before being able to create them.

You would need to configure the upper levels in order to create samples. 
The following image shows the information you need to create:

<img src="images/browser_entities_config.png" width="30%" height="30%">

To this end, please access to the XRepo landing page by typing this url in your browser: http://172.24.100.107:8080/
Click on the login option and type the credentials provided by the administrators of the system.

Below, we explain the meaning of each concept and provide examples of instantiation.

### Organization
Is the highest level in the hierarchy that groups all the information parametrized and loaded in the repository by a group of people. _Example:_ UniAndes Mechanical Engineering Research Group 

### Target System
A specific system that can be measured and operates under a specific set of conditions. _Example:_ a production line, a motor

### Experiment
Describes a broad set of aspects that the system can be used to make observations from. _Example:_ bearing failures

### Sampling
Represents the action of taking samples from the Target System under and specific set of conditions (operative conditions) during a period of time, using a specific layout of sensors.

<img src="images/browser_sampling.png" width="40%" height="40%">

### Sample
Represents a snapshot of a sensor from a system on a specific moment in time. This snapshot is a measure of the sensor's values. 

# Via File
<img src="images/browser_upload_samples.png" width="40%" height="40%">

## File Layout
The Samples File is a CSV file delimited by comma `,`. Each record in the file has a fixed set of columns and a dynamic part according to the Sampling's configuration which the samples are linked to.

Field | Format | Description
----------- | ------------- | -------------
sampling_id | string | Sampling id [(See number 1 in sampling definition)](#sampling)<br> **Example:** 5cda0162e8965c3573158e52
date_time | date | Used to find samples that were measure between a period of time<br>**Format:** yyyy-MM-dd'T'HH:mm:ss.SSS<br> **Example:** 2019-04-02T11:06:02.324
timestamp | decimal | Moment in time based on the Target System's clock or sensors clock, provide a logical order for the samples<br>**Format:** EpochSeconds.NanoSeconds(9)<br>**Example:** 1554203162.324520800
sensor_id | string | sensor's id in the respective sampling definition [(See number 2 in sampling definition)](#sampling)<br>**Example:** accelerometer_1
measure_variable* | string | Name of a variable scanned by the Sensor<br>**Example:** acceleration_x
variable_value* | decimal | Value for the scanned variable <br>**Example:** 0.000160

*Columns `[measure_variable, variable_value]` can be repeated by pairs in a record if the respective sensor can scan multiple variables at the same moment in time.
## File Example
[Here you can download](files/samples-example.csv) an example CSV with two variables (_acceleration_x_, _acceleration_y_) and its values for a sensor (_accelerometer_1_)

# Via REST
The following instructions are a graphical way to explain what REST services needs to be called to be able to create samples, this is not the suggested way to automate a process to send samples continuously. For that case, it is suggested that the application that will call the create samples service should also acquire the authentication token

## Get an authentication token
To be able to call any REST service you need to have an authentication token. This token will allow you to call any service as if you were interacting with the application via web browser. 

To get an authentication token, you need to type the following url in your browser:
http://172.24.100.107:8080/

Once you are in the landing page of XRepo, please open the Firefox Web Developer Tools by pressing F12. Go to the Network tab as shown in the next screenshot.

<img src="images/browser_authenticate.png" width="40%" height="40%">

***

Click on the login option and type the credentials provided by the administrators of the system.

When you press the login button, a POST request is sent to the system authentication endpoint with the following information:

```javascript
URL: http://172.24.100.109/api/authenticate
Method: POST
Body: {"username":"<LOGIN>","password":"<PASSWORD>"}
```
This **POST** request has in the body a JSON object that embedded the credentials for the user to be authenticated as shown in the following screenshot

<img src="images/rest_authenticate_rq.png" width="40%" height="40%">

***

Please go to the "Response" tab at the right side of the Firefox Web Developer Tools. You could see an **id_token** returned by the application as indicated by the red square in the next screenshot.
Copy & paste this **id_token** in your notepad. The token will allow you to make subsequent calls to the web services 

<img src="images/rest_authenticate_rs.png" width="60%" height="60%">

## Calling a service with the Authorization Token
Any service that requires authentication, needs to contains an **authorization** HTTP header. The value must start with the word _Bearer_. The next screenshot shows how to include the **authorization** header in a request. The example illustrates a GET request to the account endpoint, however, to create samples you need to refer to another endpoint as indicated in the next section.

<img src="images/rest_call_api_authenticated.png" width="60%" height="60%">

```
    authorization: Bearer <id_token>
```
Example
```
    authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VyIiwiYXV0aCI6IlJPTEVfVVNFUiIsImV4cCI6MTU1Nzg4Njk0OX0.-t5sG5NWI8FybTm9rcNigqW9B3Z2FyggJOZdwIpZyNdNqS-pAI-k51GsA6rZ0ZHU0xQjSZS93-D26XQAl3ttQQ
```

## Calling the create sample service

Now, you can open any Web client (e.g. Postman) and build a valid request to the "create sample" service by taking into account previous explanations.
The use of the "create sample" service has a precondition which is the creation of the scaffolding information indicated in the section "Configure the experiment context". 
If you have not created the scaffolding yet please do it. Make sure you create a sampling with at least a sensor.
Once you have created this information, check the **samplingId** and **sensorInternalId** (or sensor_id) that the system assigned to the sampling and sensors. You need to include these two parameters in the request for the system to be able to associate the measurements to the right sensor and sampling.

Below, we indicate the url, type of method and body that you need to build to consume the "create sample" endpoint.

```
URL: http://172.24.100.109/api/samples
Method: POST
Body: {
  "samplingId": "string",
  "sensorInternalId": "string",
  "dateTime": "yyyy-MM-dd'T'HH:mm:ss.SSS",
  "measurements": {
    "var":0.00
  },
  "ts": {
    "epochSeconds": 0, 
    "nanos": 0
  }
}
```
<img src="images/rest_sample_rq.png" width="60%" height="60%">

Example
```
{
  "samplingId": "5ce611b86334053ef0947233",
  "sensorInternalId": "accelerometer_1",
  "dateTime": "2019-05-25T23:58:06.470Z",  
  "ts": {
    "epochSeconds": 1558812004,
    "nanos": 463000000
  },
  "measurements": {
    "acceleration_x":0.154894,
    "acceleration_y":0.074463
  }
}
```