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
#### Stage 1: Define the device types and number. 
Now we define the properties that all the devices in the trial 

  | Device name | Device type | Number of Devices | 
  | :---------- | :---------- | :---------------- | 
  | Measure{%d} | MeasuringDevice1    | 10 |
  | Pretty{%d}  | MeasuringDevice2      | 5 | 

Define the attributes for each device type: 
#### Stage 2: Define the device properties. 
  ##### Device type: MeasuringDevice1

  | Property Name | Property type | Notes  |
  | :------------ | :------------ | :----- |
  | Serialnumber  | String         | |

  #### Device type: MeasuringDevice2

  | Property Name | Property type | Notes  |
  | :------------ | :------------ | :----- |
  | Serialnumber  | String        | |
  | Manufacturer       | String

#### Stage 3: Set the device properties.   
  ##### Device type: MeasuringDevice1
  | Device name | Device type | SerialNumber
  | :---------- | :---------- | :----- | 
  | Measure1    | MeasuringDevice1    | 104343234
| Measure2    | MeasuringDevice1    | 3234423423   
| Measure3    | MeasuringDevice1    | 4432423234   
|     .       |       .             |  .     |   
|     .       |       .             |  .     |   
|     .       |       .             |  .     |   
| Measure10    | MeasuringDevice1    | 4234233423
  
  ##### Device type: MeasuringDevice2

  | Device name | Device type | SerialNumber  | Manufacturer
  | :---------- | :---------- | :-----        | :---------------
  | Pretty1    | MeasuringDevice2    | 432423 |  CompanyA
  | Pretty2    | MeasuringDevice2    | 432      | CompanyC
  | Pretty3    | MeasuringDevice2    | 767      | CompanyB
  |     .       |       .             |  .     |   
  |     .       |       .             |  .     |   
  |     .       |       .             |  .     |   
  | Pretty5    | MeasuringDevice2    | 6765654 | CompanyC

#### Stage 4: Define the assets. 
     Similar to the devices (stage 2). 
     Lets assume we have defined one asset called *DeviceGroup*
#### Stage 5: Define the assets. 
     Similar to  the devices (stage 3). 
    

#### Stage 6: Define trial sets 
##### Trial set: Measurements in X

| Property name          | Property type | Notes            |
| :-------------         | :-------------| :--------------- |
| Release Type           | Choice        | ["Instantaneous","Continuous"] |
| Quantity (kg)          | float         | |
| Release Point name     | Choice        | ["A","B","C"]
| Release Point location | location      | [should be lat/lon (on map) or x/y coordinates (on image)]. 
| Release Radius         | float         |  | 

Now define the properties for the devices and assets that depend on the trial: 
###### MeasuringDevice1
  | Property Name | Property type | Notes  |
  | Height        |  float        |        |
  | latitude      | location_x    | Inherited from the trialset parameters. 
  | longitude     | location_y    | Inherited from the trialset parameters. 

###### MeasuringDevice2
  | Property Name | Property type | Notes  |
  | latitude      | location_x    | Inherited from the trialset parameters. 
  | longitude     | location_y    | Inherited from the trialset parameters. 

#### Stage 7: Define the trials for Measurements in X
 
  | Trial Name  | Release type  | Quantity | Release point name | release point location | release radius 
  | :---------- | :----------   | :-----   | :--------          | :--------              | :--------| 
  |   Trial1    | Instantaneous | 5        | A                  |  (32,33)               | 0.6
  |   Trial1    | Continuous    | 12       | A                  |  (32,33)               | 0.6
  |   Trial1    | Instantaneous | 5        | B                  |  (33,34)               | 0.6
  |   Trial1    | Instantaneous | 5        | B                  |  (33,34)               | 0.6




