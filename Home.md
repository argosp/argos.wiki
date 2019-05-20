# Argos - Open Source experiment management system

## Introduction

A field experiment is conducted to investigate a phenomena 
and comprises several trials that aim to investigate certain aspects of it.

Each trial comprises one or more devices that represent sensors or actuators that are deployed in the field. 
Hence, the location of the devices is usually trial dependent. 
The sensors measure the relevant quantities (such as concentration or velocity), while the actuators 
perform actions (such as initiating release of material).
To simplify the management of the devices, they are grouped into logical hierarchy. 
The logical groups are called assets.

Generally, the life cycle of an experiment has 4 stages: 
1. Design 
2. Trial setup
3. Trial execution 
4. Analysis

### Design
During the design stage the trials are first defined by stating the attributes that 
characterize each trial, and then by assigning the values of the different attributes to each trial. 
Finally, the physical deployment of the different devices is determined. 

### Trial setup
The setup stage takes place before each trial is executed. During this stage 
the the devices are deployed in the field. It is important to note that the 
deployment might be different than the design due to constrained that were not known during the design stage. 

### Trial execution
During the execution ofDuring this stage changes to the 
 the trial, the measurements from the devices are recorded. 
Some predefined reports are generated during this stage.

### Analysis 
In this stage the data is analyzed and reports are generated. 
properties of the different trials are determined, then the 


This system aims to assist to the design and setup of the trials, 
keep track on their execution and to analyze them. 

### Design overview 

Figure 1 shows the main components of the experiment management system. 

![](https://user-images.githubusercontent.com/245027/57731606-b5010300-76a3-11e9-9a52-b8430c44df8d.png)
Figure 1: Components of the experiment management system

The devices (sensors/actuators) are located in the 
field and responsible for collecting the data and sending it to
the real-time layer. 

The real-time layer (RTL) collects the data, saves it to a persistent storage device (usually through a database), real time display of the data (dashboard), alarms (to nofity on extreme events) and forward the data to other applications if necessary. In this project we use the Thingsboard project as our RTL. 
The Thingsboard system keeps track of attributes (a key value pair) 
and telemetry (key-value pair with a timestamp). Therefore the field management system
should manage the trials and the trial-related attributes. Before each trial,
the system should load the trial related attributes to the system.   

In the current design, the RTL manages the current active trial. 
The setup of the other trials (pending or completed trials) is managed in the Entity management layer (EML). 
The EML holds the properties of the trials and the layout of the devices in the field as well as 
other trial-dependent properties. 



The UI layer provides a web based interfaces to define new devices, set
their positions (deploy on the map), setup the trial layer attributes. This
layer should also provide a python API to get the list of devices and trials
and the data.
We now describe the details of each layer and the tasks for each layer.

The stages to implement are detailed in different stages.
The output of each layer should be supplied with docker or other system
that will allow fast install on a server.

## [[Data Model]]

## details 
A trial is defined by a set of properties and a list of devices. 
The properties of a trial include (at least):
* id
* start 
* end 

Each trial also includes other properties that are determined during the design of the experiment (and sometimes during its execution). 

Each trial also comprises a list of devices that are grouped in 
a hierarchy of logical groups (called assets).  
The hierarchy and the physical layout of the devices in the field is trial-dependent. 


### Components
1. Real time layer (RTL)
* General 

This layer is implemented with Thingsboard. Each device holds a list of
attributes (key-value pairs) and telemetry data (key value pair with a timestamp). Assets represent a logical group of devices (or other assests) and
can hold attributes. Dashboards are represented as a list of widgets. The
widgets are implemented in javascript/angular and exposes interfaces to the
datasources, alarms and dashboard state. Thingsboard provides REST interfrace to define the different component of the system.
2.1 Tasks
The tasks for this component are:
Polygon displaying widget Update the map (image) widget to display
GeoJSON. The schema should get as input the names of the layers.
Polygon displaying widget with quiver update the polygon displaying
widget to display quivers as well from a different source.
The widgets are JSON and could be loaded without a problem.
3
2.2 Entity Management layer (EML)
2.2.1 General
This layer manages devices, assets (group of devices or other assets) and
trials with their attributes (per project or a tenant).
The API of this layer should receive JSON from the other layers.
The layer should include a component that loads the devices sets their
attributes to thingsboard (with the REST API).
All the devices should be defined in the RTL. Their relationships and
attributes will be set according to the trial.
2.2.2 Tasks
It is necessary to design the architecture of persistance of the devices, assets
and trials.
There are few points that has to be considered:
• There are attributes that depend on the trial (for example location).
• Some attributes should be transferred down the tree of the assets.
• There should be a component that loads the attributes of the trial to
the Thingsboard.
The design should take into account the simplicity of querying the devices,
assets and trial to pandas for the API.
2.3 UI - define devices
2.3.1 General
A UI to define the devices and assets in the system.
4
The primary features of this layer are:
• Allow the definition of a device type with predefined attributes and the
creation of a group of devices (i.e. 20 devices of the same type). The
attributes should be divided between global and trial attributes (that
will be determined in the trial definition module).
• Allow the definition of assets (for example devices in the first floor, or
poles) with their attributes. Here too, attributes can be global and
trial attributes and each attribute can be heredetery or not. If it is
heredetery, then the attributes is copied to all the assets and devices
that belong to it.
• Allow the assigning of assests and devices to other assets (tree like).
The priorities will be defined in the specific document.
2.4 UI - define trials
2.4.1 General
A UI to define trials in the system. The UI should allow to define the
properties of each layer, and have a component to define the trial dependent
properties of the devices and assets.
The component that defines the loctions of the devices and assests should
be based on GIS and allow definition of layers, and annotation on the map.
The map should be either openstreetmap based or image based.
The priorities will be defined in the specific document.
5
2.5 UI - trial management
2.5.1 General
A UI layer to manage the Trials during the field experiments.
When setting a trial as the active trial, the comonent should load the
configuration to the realtime layer (through the management layer).
This UI should have a layer for logging the events during the trial.
The priorities will be defined in the specific document.
3 Stages
The current steps are:
1. Setup system (docker) and the protocol to update the server.
2. Build the Management Layer.
3. Builds Device UI component
6