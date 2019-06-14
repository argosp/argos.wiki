## Introduction. 

We use computational models to assist the design and real-time decision making 
during the experiment. 
 
The models provide predictions of the spatial concentration distribution in time.
To display in ThingsBoard (TB), we translate each time step to a series of polygons (in geoJSON format).
These are sent to TB in a specialized Device. 

Presenting data in TB is done with widgets developed in angular framework.
The widget is assigned with several entities (that are defined in the dashboard description). 


We have developed a widget in TB that displays the polygons on a map 
in TB. However, it is designed to present only the last time step, only on 
openStreetMap (no translation of the coordinates to local fig coordinates). 

## Scope 

We wish to develop a widget that will allow: 
1. Designate one of the entities in the widget as a model. 
       (it is always a single device). 
   * The fields of this device are the spatial fields. 
   * Select the properties of the polygon (full/contours, alpha and color). 

1. In the timestep of the widget, select the prediction time step to show. 
    (a slider in the HTML to select the timestep). 

## Developing a widget. 

Developing a widget in TB is covered [here](https://thingsboard.io/docs/user-guide/contribution/widgets-development/) 

## Overview on the widget 


