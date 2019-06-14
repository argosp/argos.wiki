## Introduction. 

We use computational models to assist the design and real-time decision making 
during the experiment. 
 
The models provide predictions of the spatial concentration distribution in time.
To display in ThingsBoard (TB), we translate each time step to a series of polygons (in geoJSON format).
These are sent to TB in a specialized Device. 

We have developed a widget in TB that displays the polygons on a map 
in TB. However, it is designed to present only the last time step, only on 
openStreetMap (no translation of the coordinates to local fig coordinates). 

## Scope 

We wish to develop a widget that will allow: 
1. Use scheme to 
1. Select the prediction time step to show. 
    (a slider to select the timestep). 
2. Select 
 
## Developing a widget. 

Developing a widget is explained in  

