The usage of the OpenCms plugin itself should be clear after reading this documentation, but there are some tasks 
concerning OpenCms development that are not completely obvious. So here you can find some usage hints that might be 
helpful to get you started.


## Creating a new OpenCms module

* Create the module in OpenCms
	* Administration View > Module Management > New Module
	* Input Package Name, Module Name
	* Provide additional information
	* Select "Create Modulefolder" and other folders you may need
	* Click on "Ok"
* Create the module in IntelliJ
	* File > New Module
	* Select the module type you would like to use (e.g. Java Module, Maven module)
	* Provide a module name matching the last part of the module package name used in OpenCms
	* Select module details, Click on Finish
	* Right click on the newly created module in the Project tree, select "Open Module Settings"
	* Click on the tab "OpenCms Module"
	* Check the option "Is OpenCms Module"
	* Click "Ok"
* Sync the module with OpenCms
	* Select the module
	* Either right click and select "OpenCms > Sync selected Module" or select the same action from the OpenCms menu in 
	  the main menu
	
The initial sync creates the missing local folders. Now you can start coding.

We are thinking about implementing some functionality to automate some of these steps, but we don't have a specific 
schedule.


## Syncing compiled classes

Many modules use Java classes that are usually stored under `/system/local/[Module Package Name]/classes`. If you want 
to sync classes to OpenCms then the classes folder in your module's local VFS root must be configured as your compiler
target. 

* Open IntelliJ's Module Settings (File > Project Structure > Modules)
* Select the module you want to configure
* Select the tab "Paths"
* Select the option "Use module compile output path"
* Configure "Output path" to point to the classes folder in your module's VFS folder structure
* Switch to the tab "Sources"
* If the classes path can be found under "Excluded paths", remove it by clicking the little "x" to the right

When you are using version control you might want to exclude the content of the classes folder, since usually compiled
classes are not put into the VCS.

Sometimes it happens that IntelliJ "forgets" that you want to see the classes folder (e.g. after importing or refreshing
Maven projects). If the classes folder is hidden, do the following:

* Open IntelliJ's Module Settings (File > Project Structure > Modules)
* Select the module you want to configure
* Select the tab "Sources"
* Remove the classes folder from the Excluded Paths section by clicking the little "x" to the right

We would like to improve the handling of compiled classes by automatically syncing whatever target folder you have 
configured, but we don't have a specific schedule. 


## Pitfalls when deleting files from the VFS

It is important to know that deletions aren't done right away in the VFS. Resources are only marked as deleted until 
they have been published. If you delete a file from the VFS using auto sync, then create a new file of the same name 
and you then try to sync it you will run into an error. The CMIS interface tells the plugin that the file doesn't exist. 
But if the file is pushed to the VFS, OpenCms throws an Exception because a file to be created already exists. That's 
why the auto publish mode is set to "FILECHANGE" by default, because that way a deletion is published right away and 
that specific error is avoided. But keep in mind that this might be an issue if you turn auto publish off.


## Limitations of the export point handling

to be written
