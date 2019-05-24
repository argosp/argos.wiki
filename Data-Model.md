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
```
## Trial 
trial {
   name: 
   begin: 
   end:
   entities: [
           name: <device or asset name>
           properties : {
                 <property name>:<value>
           }
    ]     
}
```

## Experiment - Trials
```
experiment {
  id:
  name:
  begin: 
  end: 
  trialSet:{
      name: [ <trial> ] 
  }
}
```