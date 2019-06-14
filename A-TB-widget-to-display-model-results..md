## Introduction. 

We use computational models to assist the design and real-time decision making 
during the experiment. 
 
The models provide predictions of the spatial concentration distribution in time.
To display in ThingsBoard (TB), we translate each time step to a series of polygons (in geoJSON format).
These are sent to TB in a specialized Device. 

Presenting data in TB is done with widgets developed in angular framework.
The widget is assigned with several entities (that are defined in the dashboard description). 

The map widget has an option to show a polygon. But it is restricted to a single polygon, 
and therefore does not fit to our needs. 

We have developed a widget in TB that displays the polygons on a map 
in TB. However, it is designed to present only the last time step, only on 
openStreetMap (no translation of the coordinates to local fig coordinates). 

## Scope 

We wish to develop a widget that will allow: 
1. Allow the map to be from a streetmap or figures. 
1. Designate one of the entities in the widget as a model. 
       (it is always a single device). 
   * The fields of this device are the spatial fields. 
   * Select the properties of the polygon (full/contours, alpha and color). 

1. In the timestep of the widget, select the prediction time step to show. 
    (a slider in the HTML to select the timestep). 


## Developing a widget. 

Developing a widget in TB is covered [here](https://thingsboard.io/docs/user-guide/contribution/widgets-development/) 

## Overview on the existing widget 

The current widget assumes that the attributes are a string , each contains a geoJSON. 

```javascript
self.onInit = function() {
    self.ctx.map = new TbMapWidgetV2('openstreet-map',
        false, self.ctx);

    
    self.mapleaflet = self.ctx.map.map.map;
    // Temporary. 
    self.mapleaflet.setView([32, 34.95], 9);

}


self.onDataUpdated = function() {

    for (var i in self.mapleaflet._layers) {
        if (self.mapleaflet._layers[i]._path !==
            undefined) {
            try {
                self.mapleaflet.removeLayer(self.mapleaflet
                    ._layers[i]);
            } catch (e) {
                console.log("problem with " + e + self.mapleaflet
                    ._layers[i]);
            }
        }
    }


    for (i = 0; i < self.ctx.data.length; i++) {

        var dataitem = self.ctx.data[i];
        // Parsing the geoJSON. 
        var value = String(dataitem.data[0][1]).replace(/'/g, '"');
        var parsed = JSON.parse(value);

        // Getting the feature from geoJSON.
        try {
            geojsonFeature = parsed.features;
        } catch (err) {
            geojsonFeature = null
        }

        var myStyle = {
            "color": dataitem.dataKey.color,
            "opacity": 0.8
        };

        // Adding the JSON to the map.
        try {
            L.geoJSON(geojsonFeature, {
                 style: myStyle
            }).addTo(self.mapleaflet);
        } catch (e) {
            console.log(e);
        }
        
    }
    self.ctx.map.update();
}


self.onResize = function() {
    self.ctx.map.resize();
}

self.getSettingsSchema = function() {
    var tbScheme = TbMapWidgetV2.settingsSchema('openstreet-map');
    return tbScheme;
}

self.getDataKeySettingsSchema =
    function() {
        return TbMapWidgetV2.dataKeySettingsSchema('openstreet-map');
    }

self.actionSources = function() {
    return TbMapWidgetV2.actionSources();
}

self.onDestroy = function() {}
```

The code for the TbMapWidgetV2 is covered in [here](https://github.com/thingsboard/thingsboard/blob/b8516e68a546da9e281c14ace3e990026854ea9b/ui/src/app/widget/lib/map-widget2.js)



## Roadmap 

1. The first priority is to modify the current widget to work with image (and apply a transform on 
the coordinates of each polygon). 
2. Allow the presentation of different time steps. 
   This can be done by changing the attribute to hold a list of (time stamp,strings) values. 
   A slider should allow the user to switch between them. 
3. Add the option to use the widget as the original widget 
   and designate one device that will hold the JSON predictions in time. 

