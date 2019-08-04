## Devices 
The properties of the device should be determined during the 
definition of the experiment. These properties are **not** 
trial dependent. 
```
device:{
      name:
      type: 
      contains:[
         device|asset
      ],
      properties: {  
            <property name>:<value>
      }        
}
```
## Assets
The properties of the assets should be determined during the 
definition of the experiment. These properties are **not** 
trial dependent. 
```
asset {
  name:
  type: 
  contains:[
      device|asset
  ]
  properties : {
       <property name>:<value>
  }
}
```
## Trial Set 
A trial set is used to plan which properties will be part of the trial instance attributes. 

The entities item defines the trial dependent properties of the 
assets or device. When the template is initiated, the properties of the device 
are determined. 
```
trialSet {
   name: 
   properties : {
                 begin: date/time
                 end: date/time
                 <property name>:<type>
   },
   entities: [ 
               { 
                  name: <device or asset name>,
                  type : asset | device
                  properties : {
                       <property name>:<type>
                  }
               }
    ]     

}
```

The trial inherits a template. The properties of the trial are defined by the 
template. 

Sets the values of the devices/assets in the different trials. 
```
trial{
   name: 
   trialTemplate : <name>
   begin: date/time
   end: date/time
   properties : {
                 <property name>:<value>
   },
   entities: [ 
               { 
                  name: <device or asset name>,
                  type : asset | device
                  properties : {
                       <property name>:<value>
                  }
               }
    ]     
}
```

## Experiment
```
experiment {
  id:
  name:
  begin: 
  end: 
  trialSet:{
      name:  <triaTemplatel>  
  }
}
```

# Example for an instantiation of a datamodel. 


## Experiment 1. 

Experiment 1 is first defined by stating its attributes. 
* Begin: 1/1/2000
* End:   1/2/2000 
* TrialSets: 
        - Measurements in X

Then we state the properties that all the devices have in the trial. 

  | Property Name | Property type | 
  | :------------ | :------------ | 
  | latitude      | location_x    | 
  | longitude     | location_y    | 
 

### Devices: 
Now we define the properties that all the devices in the trial 

  | Device name | Device type | Number of Devices | 
  | :---------- | :---------- | :---------------- | 
  | Measure{%d} | Measure1    | 10 |
  | Pretty{%d}  | Pretty      | 5 | 

Define the attributes for each device type: 
  - Device type 1: Measure1
  | Property Name | Property type | Notes  |
  | :------------ | :------------ | :----- |
  | Height        | float         | |
  | latitute      | location_x    | These two attributes 
  | longitude     | location_y    | 
  

This create   

### Trial set: Measurements in X

| Property name          | Property type | Notes            |
| :-------------         | :-------------| :--------------- |
| Release Type           | Choice        | ["Instantaneous","Continuous"] |
| Quantity               | float         | |
| Release Point name     | Choice        | ["A","B","C"]
| Release Point location | location      | [should be lat/lon (on map) or x/y coordinates (on image)]. 
| Release Radius         | float         |  | 

    
