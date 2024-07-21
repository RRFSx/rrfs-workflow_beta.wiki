# config/ structure
### config.* file sourcing order in runtime
`   [config.pre] --> config.${MACHINE} -> config.base -> config.${task_id}`

### resources/config.* file sourcing order in setup_xml.py
`   [config.pre] --> config.${MACHINE} -> config.base -> [config.realtime if it is a realtime run] -> config.${task_id}`   
**NOTE**: resource config files are only visible in the workflow setup process and are not needed in runtime
    
### config.pre* files:
  These optional files preamp some variables to provide some automation, such as for Jet realtime runs. Examples: 
```
         config/config.pre.jet_hrrrv5  
         config/resources/config.pre.jet_hrrrv5 
```
They can be found in ${HOMErrfs}/workflow. `setup_exp.py` will copy them to config.pre under ${EXPDIR}
    
### config.base
Most workflow settings go into this file

### config.${MACHINE}
Define machine-dependent settings, such as `COMINgfs`, `COMINrap`, etc.  
For resource configuration, this file defines    
`ACCOUNT, QUEUE, PARTITION, RESERVATION, NODES, WALLTIME, NATIVE, MEMORY`   
for different machines



