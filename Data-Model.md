## Devices 
```
device:{
      name:
      type: 
      properties: {  
            <property name>:<value>
      }        
}
```
## Assets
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
## Trial 

The trial template is used to plan which properties will be part of the trial instance attributes
```
trialTemplate {
   name: 
   begin: date/time
   end: date/time
   entities: [
           name: <device or asset name>
           properties : {
                 <property name>:<type>
           }
    ]     
}
```

```
trial{
   name: 
   begin: date/time
   end: date/time
   entities: [
           name: <device or asset name>
           properties : {
                 <property name>:<value>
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
      name: [ <triaTemplatel> ] 
  }
}
```