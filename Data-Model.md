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
## TrialTemplate 

The trial template is used to plan which properties will be part of the trial instance attributes. 

The entities item defines the trial dependent properties of the 
assets or device. When the template is initiated, the properties of the device 
are determined. 
```
trialTemplate {
   name: 
   begin: date/time
   end: date/time
   properties : {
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

### Trial set 1

{| class="wikitable"
|+ Caption: Trialset 1
|-
! h1
! h2 
! h3
|-
| 1
| 2
| 3
|-
|}



