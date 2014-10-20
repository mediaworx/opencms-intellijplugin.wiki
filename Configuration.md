## Project Settings

The OpenCms plugin can be configured on a per project basis. That way a different plugin configuration for each
of your OpenCms projects can be provided.

![Project Settings Screen](/screens/1-PluginConfiguration.png)

### Activate Plugin for this Project

By checking this option the OpenCms plugin can be activated for the current project.

### CMIS Repository

### Username

### Password

### OpenCms Webapp Root

### Module Naming Scheme

### Default Local VFS Root

### Default Sync Mode

### Ignore Files

### Ignored Folders

### Plugin Connector

By checking the option "Use the Plugin Connector" ...

### Connector URL

### Auto Publish Mode

### Pull Meta Data

By checking the option "Enable Meta Data Pull (VFS module and resource meta data will be pulled to the manifest root)" ...

### Manifest Root

### Use Meta Variables 

By checking the option "Replace UUIDs (structure, resource) and dates (created, modified) with placeholders when pulling resource meta data" ...


## Module Settings

Each IntelliJ module can be marked to represent an OpenCms module. Usually that's all you have to do, but you can
override some project default settings here if needed.

![Module Settings Screen](/screens/2-ModuleConfiguration-version.png)

### Is OpenCms module

Check this option if the IntelliJ module represents an OpenCms module. Further options are only visible if this
option has been checked.

### OpenCms Module Package Name

* Use Default (preselected): 
* Use module specific name

### Local VFS Root path

* Use project default path (preselected):
* Use module specific path: 

### Sync Mode

* Use project default sync mode (preselected):
* Use module specific sync mode: 

### Module Version

By checking the option "Set specific module version in manifest" ...