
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