## Project Settings ################################################################

The OpenCms plugin can be configured on a per project basis. That way a different plugin configuration for each
of your OpenCms projects can be provided.

To get to the OpenCms plugin configuration click on File > Settings > Project Settings > OpenCms Plugin.

[[/screens/1-PluginConfiguration.png]]

### Activate Plugin for this Project

By checking this option the OpenCms plugin can be activated for the current project.

### CMIS Repository

The Url of the OpenCms CMIS (Content Management Interoperability Services) interface. If you have a standard local
OpenCms installation you can use the default `http://localhost:8080/opencms/cmisatom/cmis-offline/`. If you are running
OpenCms in your web container's root context, then use `http://localhost:8080/cmisatom/cmis-offline/`.

For more information on CMIS have a look at the corresponding [Wikipedia page](http://en.wikipedia.org/wiki/Content_Management_Interoperability_Services).

### Username

The username to use for accessing OpenCms, e.g. "Admin".

### Password

The password to use for accessing OpenCms, e.g. "admin".

### OpenCms Webapp Root

Path to your OpenCms webapp's root folder, e.g. `/usr/local/tomcat/webapps/opencms`. When on Windows, then provide
the drive letter followed by a colon, e.g. `C:/my/path/to/webapps/opencms`. You can input backslashes here,
they are converted to forward slashes automatically.

### Module Naming Scheme

The naming scheme for your OpenCms modules. Let's say you have the following modules:

* com.mycompany.opencms.contentdefinition
* com.mycompany.opencms.templates

Then the naming scheme would be `com.mycompany.opencms.${modulename}`. The variable `${modulename}` is replaced by the
name of the IntelliJ module. When configuring a specific module you may provide a module name that differs from the
naming scheme.

### Default Local VFS Root

Each IntelliJ module representing an OpenCms module must have a folder where OpenCms resources are to be stored
(configured relative to the module root). The default path is `src/main/vfs`. There you'll find all OpenCms resources
like `system/modules/com.mycompany.opencms.templates/templates/myTemplate.jsp`. When configuring a specific module you
may provide a local VFS root that differs from the default.

### Default Sync Mode

The OpenCms plugin for IntelliJ offers three different Sync Modes:

* PUSH - local FS is master, VFS resources not existing locally will be deleted from the VFS, all changes made in to
Resources in OpenCms are overwritten.
* SYNC - sync files to and from the VFS based on the modification date. Changes can be made to your local files and in
OpenCms.
* PULL - VFS is master, local resources not existing in the VFS will be deleted from the RFS, changes made to local
files are overwritten by the corresponding files in the VFS.

Here you can select the default behaviour for all your modules, but when configuring a specific module you may provide
a sync mode that differs from the default.

### Ignored Files and Ignored Folders

Here you can configure which files and folders are not to be synced to the OpenCms VFS. Usually you will want to
exclude meta files of version control systems like Git or SVN or "desktop.ini" files that can be found on Windows
machines in folders containing images. The default values should be sufficient in most cases. If you happen to have
some files or folders you want to exclude from syncing that are missing from the default lists, add them here.

Ignored files and folders use Regular Expressions. Dots (".") have to be escaped ("\.") if meant literally.
You can use the full Regular Expression syntax, e.g.:

* `.*` can be used as wildcard
* `.+` matches at least one character
* `[0-9]+` matches 1-n numbers
* `[a-z]+` matches 1-n lowercase letters
* `[A-Z]+` matches 1-n uppercase letters

Use the search engine of your choice to find out more about the power of Regular Expressions.

### Plugin Connector

The plugin connector is an additional component of the plugin that "talks" to the IDE connector, an OpenCms module that 
must be installed in your local OpenCms instance before it can be used. The plugin connector enables additional 
functionality like publishing and meta data pull. For information on how to install the
IDE connector module in OpenCms please refer to
 "[[Installing the IDE Connector|2 Installation#installing-the-ide-connector]]".

By checking the option "Use the Plugin Connector" all options concerning the connector are enabled and can be configured.

### Connector URL

The URL of the JSP acting as the IDE Connector in OpenCms. If you have a standard local OpenCms installation you can use 
the default `http://localhost:8080/opencms/opencms/system/modules/com.mediaworx.opencms.ideconnector/connector.jsp`. 
If you are running OpenCms in your web container's root context, then use 
`http://localhost:8080/opencms/system/modules/com.mediaworx.opencms.ideconnector/connector.jsp`.

### Auto Publish Mode

The OpenCms plugin for IntelliJ offers three different auto publish modes:

* OFF - Nothing will be published automatically
* FILECHANGE - File changes (delete, move and rename) will be published automatically. This is the default setting.
* ALL - All resources synced to the VFS will be published automatically

### Pull Meta Data

OpenCms resources have additional meta data (e.g. IDs and optional properties) that is not synced along with the files 
because real file systems usually don't offer this kind of meta data. If the option "Enable Meta Data Pull" is checked, 
then the meta data will be pulled each time you sync resources (files and/or folders) to or from the VFS. All resource 
meta data is stored in the Manifest Root (see below) as separate XML files. Meta data for files is stored in files 
named `[filename].ocmsfile.xml`, meta data for folders is stored in files named `[foldername].ocmsfolder.xml`. The 
folder structure under the manifest root reflects the folder structure of the VFS.

Example for a meta data file:

	<fileinfo>
		<file>
			<source>${source}</source>
			<destination>${destination}</destination>
			<type>plain</type>
			<uuidstructure>0e436b9f-5c5d-11e3-91b4-210cc9a3bba6</uuidstructure>
			<uuidresource>0e436ba0-5c5d-11e3-91b4-210cc9a3bba6</uuidresource>
			<datelastmodified>Thu, 05 Dec 2013 23:31:52 GMT</datelastmodified>
			<userlastmodified>Admin</userlastmodified>
			<datecreated>Tue, 03 Dec 2013 20:54:09 GMT</datecreated>
			<usercreated>Admin</usercreated>
			<flags>0</flags>
			<properties/>
			<relations/>
			<accesscontrol/>
		</file>
		<siblingcount>1</siblingcount>
	</fileinfo>

### Manifest Root

The folder where meta data is stored (relative to the module roots). The default value is `src/main/manifest`.

### Use Meta Variables 

Meta data can be quite annoying when your files are under version control. Each sync of a resource results in a changed 
meta data file as well because dates have changed. If the VCS contains new files they are automatically created locally 
when syncing, resulting in different IDs for each developer. If multiple developers are working on the same modules it's 
very likely they will run into merge conflicts pretty fast. Since the dates and IDs usually aren't relevant for version 
control, you have the option to replace those values with placeholders, so conflicts are avoided. The placeholders will 
later be replaced with generated values when generating module manifests.

You can enable this functionality by checking the option "Replace UUIDs (structure, resource) and dates (created,
modified) with placeholders when pulling resource meta data".

Example for a meta data file with replaced variables:

	<fileinfo>
		<file>
			<source>${source}</source>
			<destination>${destination}</destination>
			<type>plain</type>
			<uuidstructure>${uuidstructure}</uuidstructure>
			<uuidresource>${uuidresource}</uuidresource>
			<datelastmodified>${datelastmodified}</datelastmodified>
			<userlastmodified>Admin</userlastmodified>
			<datecreated>${datecreated}</datecreated>
			<usercreated>Admin</usercreated>
			<flags>0</flags>
			<properties/>
			<relations/>
			<accesscontrol/>
		</file>
		<siblingcount>1</siblingcount>
	</fileinfo>



## Module Settings ################################################################

Each IntelliJ module can be marked to represent an OpenCms module. To get to the module settings choose
File > Project Structure > Project Settings > Modules, select a module and click on the "OpenCms Module" tab.

[[/screens/2-ModuleConfiguration-version.png]]

### Is OpenCms module

Check this option if the IntelliJ module represents an OpenCms module. Further options are only visible if this
option has been checked.

If all your modules follow the standard patterns defined in the project settings, then checking this option is all you
have to do here. The following options are only needed if some of your modules don't follow the standard patterns.

### OpenCms Module Package Name

* Use Default (preselected): Automatically generate the module package name according to the naming scheme provided
  in the project settings
* Use module specific name: If you select this option you can provide a differing module package name

### Local VFS Root path

* Use project default path (preselected): Use the default path provided as "Default Local VFS Root" in the project
  settings
* Use module specific path: If you select this option you can provide a differing path

### Sync Mode

* Use project default sync mode (preselected): Use the default sync mode provided as "Default Sync Mode" in the project
  settings
* Use module specific sync mode: If you select this option you can provide a differing sync mode

### Module Version

The module version numbers are automatically increased by OpenCms whenever a module is edited and saved. Usually your
local module version numbers are not representing real version numbers. By checking the option "Set specific module
version in manifest" you can provide a version number that is to be set in the module manifest. You can provide
any String here. We actually use this field to set the Maven variable `${moduleversion}` in our manifests, the real
version numbers are then provided by a Maven pom and integrated during a Maven build process.