Figure 1 shows the main components of the experiment management system. 

![](https://user-images.githubusercontent.com/245027/57731606-b5010300-76a3-11e9-9a52-b8430c44df8d.png)
Figure 1: Components of the experiment management system

## Sensors/actuators
The sensors and actuators (devices) are located in the 
field and responsible for collecting the data and sending it to
the real-time layer. 

## Real-time layer (RTL)
The real-time layer (RTL) collects the data, saves it to a persistent storage device (usually through a database), real time display of the data (dashboard), alarms (to nofity on extreme events) and forward the data to other applications if necessary. 

In this project we use the [Thingsboard](https://www.thingsboard.io) project as the RTL. 
The Thingsboard system keeps track device telemetry (key-value pair with a time stamp). 
Thingsboard also hold the attributes (a key value pair) 
of devices and assets that is needed for the dashboards. 

## Entity management layer (EML)
In the current design, the RTL manages only the current active trial. 
The setup of the other trials (pending or completed) is managed in the Entity management layer (EML). 
The EML holds the properties of the trials and the layout of the devices in the field as well as 
other trial-dependent properties. 

This layer should also provide a python API to get the list of devices and trials
and the data.

## User Interface (UI)
The UI layer provides a web based interfaces to define new devices, set
their positions (deploy on the map), setup the trial layer attributes. 

We now describe the details of each layer and the tasks for each layer.

The stages to implement are detailed in different stages.
The output of each layer should be supplied with docker or other system
that will allow fast install on a server.


Therefore the field management system
should manage the trials and the trial-related attributes. Before each trial,
the system should load the trial related attributes to the system.   
