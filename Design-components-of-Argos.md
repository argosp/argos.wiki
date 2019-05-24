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

The UI layer provides a web based interfaces to perform the following tasks
* **Experiment**: Define a new experiment. 
* **Device and groups (assets)**: Define the devices and assets.
* **Trial definition**: Define trial properties (metadata). 
* **Trial Management**: Define trials (values of properties) and set the state of the 
                        trial (setup, execution and complete). 
                         
### UI component for Experiment management
_Overview:_ A UI for the definition of a new experiment.  

_primary functions_: Define a new experiment and the definition of the 
account and password for the Tenant. 

### UI component for Device and groups (assets)
_Overview:_ Define devices and assets for the experiment. 

_primary functions_: 
* Add new one or more device. 
  * If multiple devices are deed, it should be possible to 
    set the initial ID.
  * Set a list of names to add calculated devices. These will be 
    appended to the device name 
* Add new one or more assets.

### UI component for Trial definition
_Overview:_ Define the trials. 

_primary functions_: 

* Define a trial set. 
  Each trial set is characterized by: 
  *  A list of properties.  
    1. A number (integer, float or limited within range). 
    2. A string (free text or from a list). 
    

A UI to define the trials and its properties and trial-dependent properties
of devices and assets in addition to the location. 

Note that all the trial-depedendent properties should have a design 
and implementation (execution) phase. During the execution of the trial, 
the properties could change. 

The primary components of this layer are: 

* Define the properties of trials. 

* UI to set the trial-dependent properties of the devices. 
  
       Setup the location of assets will be refred to the devices and assets that it contains. 
  
       Location is always a trial-dependent properties.
       The location can be either related to a map or related to an image (in which case a scale 
       and base coordinates are required. 
       
       When the map is image based, the location should be relative (0..1) in each axis. 
       However, setting the devices is usually done in the real coordinates (either in meters or in utm). 
       So when the location is an image type, we need two sets of locations: real and relative. 
	
       The component to setup devices on map/image should be able to export to QGIS. 
       And allow annotations of text, arcs and distance from specific points. 
       Also setup devices along arcs or lines (at equidistance or pre sepecified distances). 
 
 ### UI component  for Trial Management