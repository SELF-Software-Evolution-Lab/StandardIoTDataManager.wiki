# Preconditions

## Access to App
To be able to connect to the application either through the gui or the api rest it is necessary to do it through to URL.

[http://xrepo.westus2.cloudapp.azure.com:8080](http://xrepo.westus2.cloudapp.azure.com:8080)

## Configure the experiment context
Samples are the lowest entities in the hierarchy level of the experiment context, they require multiple entities to exist on the Repository before being able to create them.

You would need to configure the upper levels in order to create samples. 
The following image shows the information you need to create:

<img src="images/browser_entities_config.png" >

To this end, please access to the XRepo landing page by typing this url in your browser: http://xrepo.westus2.cloudapp.azure.com:8080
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

<img src="images/browser_sampling.png" width="50%" heigth="50%">

### Sample
Represents a snapshot of a sensor from a system on a specific moment in time. This snapshot is a measure of the sensor's values. 

# Sample creation methods

There are many ways in which a sample can be uploaded to XRepo:

[[Create samples via File]] <br>
[[Create samples via REST]] <br>
[[Create samples via REST (Postman)|Create samples via API calls with Postman]]
