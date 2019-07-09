1. Building a basic Entity management layer (EML):

    The EML exposes an interface (graphQL or REST) and 
    should execute the corresponding actions on Thingsboard (through its REST API or the using the pyargos 
    package). 

    The interface should allow: 
    1. Define a new Experiment. 
    2. Define the devices in the experiment. 
       * The devices are defined by: 
         - name 
         - type 
       * Creation of a single device or a list of devices (with the name <name><id>). 
       * Define the device attributes. 
         - Attribute name
         - Attribute type: string, number or location (longitude, latitude).
    3. Define the assets in the experiment. 
        * The assets are defined by: 
                      - name 
                      - type
        * Creation of a single asset or a list of assets. 
    4. Define the TrialSet: 
        * The trial are defined by: 
                     - ID 
                     - begin 
                     - end
       * Define the trial attributes. 
         - Attribute name
         - Attribute type: string, number or location (longitude, latitude).
    5. Define the trials in the TrialSet. 
        * The value of the attributes in the trial. 
        * Define relations between devices/assets in the trial. 
                  - Relations are directional (to and from and defined by their type).
                    The type is string.  'Contained' 
        * Define attributes for device/assets in the trial.
            The attributes are defined by:  
             - Attribute name
             - Attribute type: string, number or location (longitude, latitude).

             The values pf the trial-related  device/asset attributes 
             depends on the (Trial,Device) key. 
             Allow recursive setting of attributes in contained devices. 

    6. Load a trial to Thingsboard: 
        * Set attributes and relations of the trials, devices and assets 
          of the trial

2. Basic UI:
    1. Define Experiment, TrialSet, Trials, Devices and Assets. 
    2. Define a UI to place the devices on the map (or image). 

3. Build python interface to get the Experiment, TrialSet, Trials, Devices and Assets
   from the EML. 
   
   
       
                
        

