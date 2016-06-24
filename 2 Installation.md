## Installing the OpenCms plugin using IntelliJ's plugin repository

The OpenCms plugin for IntelliJ can be installed like any other IntelliJ plugin:

* Open IntelliJ's Plugin settings dialog (either File > Settings > Plugins if a project is open, or  Configure >
  Plugins from the Welcome screen)
* Click on "Browse Repositories"
* Locate "OpenCms" (you can filter the list by using the search bar in the dialog's top right corner)
* Right click on "OpenCms" and choose "Download and Install"
* Close the repository dialog
* Close the Settings dialog by clicking "OK"
* In the confirmation dialog choose "Restart"

## Installing the IDE Connector

The OpenCms IDE Connector provides a simple JSON interface to OpenCms for IDEs like IntelliJ. It is needed if you 
want to use the OpenCms plugin's extended functionality like pulling module and resource metadata, publishing
resources and importing modules.

The IDE Connector is an OpenCms module that must be installed on your local instance. Here's how it can be done:

* Download the IDE connector module [[com.mediaworx.opencms.ideconnector_x.x.zip|https://github.com/mediaworx/opencms-ideconnector/raw/master/service/com.mediaworx.opencms.ideconnector_1.9.zip]] to your local hard drive
* Login to OpenCms with admin rights
* Switch to the administration view
* Click on "Module Management"
* Click on "Import module with HTTP"
* Select the module zip from your local file system
* Click on "OK"
* Monitor the console output, wait for "... the module has been imported"
* Click on "OK"
* Restart your servlet container


------------------------------------------------------------------------------------------------------------------------
Next: [[Configuration|3 Configuration]]
