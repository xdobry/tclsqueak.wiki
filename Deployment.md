There is some old deployment support but not easy to use and hidden
* Configuration Map (Object in IDE::SystemConfigMap)
* Configuration Map Browser
* Directory Deployer (can be lunch from Configuration Map Browser)
* TclKit Deployer (need ConfigurationMap is plug in)

## Target Functionality

Deployment is export similar to Eclipse Functionality.
Generation of exe files need to be very easy.

The user need to
* select components (use already selected as predifined)
* start script (use main methods or newBrowser, Class Initializations)
* target file (the name is already predefined, depended on component)
* for tclkit (the executable need to be specified)
* Target system (could be checkbox, (one or many), linux, windows, tclkit)

Deploying exe and tclkit is very similar. 
Following need to be done in background
* compute required components (also system components like XOTcl or Tk need to be considered, currently where is no possibility to set Tk dependency, or set system dependencies)
* create start script (tcl)
* create start script sh or bat which lunch the start script with tcl interpreter
* copy xotcl if needed to tclkit

## Refactoring Idees

The refactoring should divide following concepts
* Deplyoment/Application Definition (ConfigMap - perhaps dict can/should be used)
* Deployer (Something that can de deployment)
* UI (GUI for define and lunch deployment), Save/Load deployment definition as file

The target dir should be stored for reuse also locations of exe files.


