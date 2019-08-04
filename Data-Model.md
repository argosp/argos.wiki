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

This is the workflow for the design stage. 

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
     Lets assume we have defined 5 asset called *DeviceGroup1,DeviceGroup2,...*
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
  | :-------------         | :-------------| :--------------- |
  | Height        |  float        |        |
  | latitude      | location_x    | Inherited from the trialset parameters. 
  | longitude     | location_y    | Inherited from the trialset parameters. 

###### MeasuringDevice2

  | Property Name | Property type | Notes  |
  | :-------------         | :-------------| :--------------- |
  | latitude      | location_x    | Inherited from the trialset parameters. 
  | longitude     | location_y    | Inherited from the trialset parameters. 


###### Asset DeviceGroup (defined as stage 4). 
  | Property Name | Property type | Notes  |
  | :-------------         | :-------------| :--------------- |
  | latitude      | location_x    | Inherited from the trialset parameters. 
  | longitude     | location_y    | Inherited from the trialset parameters. 


#### Stage 7: Define the trials for Measurements in X
 
  | Trial Name  | Release type  | Quantity | Release point name | release point location | release radius 
  | :---------- | :----------   | :-----   | :--------          | :--------              | :--------| 
  |   Trial1    | Instantaneous | 5        | A                  |  (32,33)               | 0.6
  |   Trial2    | Continuous    | 12       | A                  |  (32,33)               | 0.6
  |   Trial3    | Instantaneous | 5        | B                  |  (33,34)               | 0.6
  |   Trial4    | Instantaneous | 5        | B                  |  (33,34)               | 0.6

Now we should define the trial-dependent properties of each device. 
However, since it is a lot of work we first define the 
relations per trial. 

| Trial Name  | Asset             | Contains | 
| :---------- | :----------       | :-----
|   Trial1    | DeviceGroup1      | Measure1,Measure2,Pretty1
|   Trial1    | DeviceGroup2      | Measure3,Measure4,Pretty2
|   Trial1    | DeviceGroup3      | Measure5,Measure6,Pretty3
|   Trial1    | DeviceGroup4      | Measure7,Measure8,Pretty4
|   Trial1    | DeviceGroup5      | Measure9,Pretty5

Now we can set the locations of the assets 
(and they will determine the locations of the devices inside them). 

Generally, it should be possible to clone an attribute from a father to all the 
devices it contains. 

| Trial Name  | Asset             | location | 
| :---------- | :----------       | :-----
|   Trial1    | DeviceGroup1      | (x,y)
|   Trial1    | DeviceGroup2      | (x1,y1)
|   Trial1    | DeviceGroup3      | (x2,y2)
|   Trial1    | DeviceGroup4      | (x3,y3)
|   Trial1    | DeviceGroup5      | (x4,y5)
|   Trial1    | Measure10         | (x5,y6)

Now we should set the properties of the devices/assets in each trial 

##### For MeasuringDevice1:

| Trial Name  | Device Name    | Height
| :---------- | :----------    | :-----
|   Trial1    | Measure1       | 1
|   Trial1    | Measure2       | 4.5
|   Trial1    | .       | 2
|   Trial1    | .       | 44
|   Trial1    | Pretty1       | 12
|   Trial1    | Pretty2       | 12
|      .      |   .     |
|      .      |   .     |

##### For MeasuringDevice2:

| Trial Name  | Device Name    | Height
| :---------- | :----------    | :-----
|   Trial1    | Measure10      | 1

**Note** 
Because it is a lot of work to setup one trial, it should be possible 
to clone trials and to set values to properties be grouping in the GUI

**Note** 
In the execution stage, it is possible to change the relations and attributes of the devices 
and the assets. 




