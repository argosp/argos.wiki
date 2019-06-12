## An open Source experiment management system

A field experiment is conducted to investigate a phenomena 
and comprises several trials that aim to investigate certain aspects of it.

Each trial comprises one or more devices that represent sensors or actuators that are deployed in the field. 
Hence, the location of the devices is usually trial dependent. 
The sensors measure the relevant quantities (such as concentration or velocity), while the actuators 
perform actions (such as initiating release of material).
To simplify the management of the devices, they are grouped into logical hierarchy. 
The logical groups are called assets.

This system aims to assist to the design and setup of the trials, 
keep track on their execution and to analyze them. 

Generally, the life cycle of an experiment has 4 stages: 
1. **Experiment Design** : 

    An experiment comprises one or more _Trialsets_. Each trial set is defined 
    by the list of properties that define each trial and a list of associated devices. 
 
    Define the values of the properties of different trials and design 
    devices deployment (set up physical locations).     
         
2. **Trial setup**:

    The setup stage takes place before each trial is executed. During this stage, 
    the devices are deployed in the field. Since the location of the devices 
    might be different than the design stage, it is necessary to update the location 
    of the devices in the trial. 

3. **Trial execution** :

    During the execution during this stage changes to the 
    trial, the measurements from the devices are recorded. 
    Some predefined reports are generated during this stage.

4. **Analysis**:

    In this stage, the data is analyzed and reports are generated. 


