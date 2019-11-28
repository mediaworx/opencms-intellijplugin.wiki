## Tools Menu ################################################################

[[/screens/3-ToolsMenu.png]]

All functions of the OpenCms plugin for IntelliJ can be triggered through the Tools menu. All menu actions can be 
controlled by keyboard shortcuts (on Windows) by pressing Alt+T, P followed by the underlined character of the action you
want to execute. The keyboard shortcuts are displayed in brackets after the respective command in the list below.
On a Mac, keyboard shortcuts are available too. You can activate to the OpenCms menu by pressing Ctrl+F2, followed by "T", 
then you can open the OpenCms menu by selecting it with the arrow down key and pressing the arrow right key. Unfortunately 
on a Mac the keyboard shortcut characters are not usable, so you have to use your arrow keys to select the action you want to 
execute.

### Syncing ################################

When you are triggering a sync action, resources get synced from the local file system to OpenCms or vice versa 
(depending on your Sync Mode settings). If you sync a folder, all resources contained in the folder are synced 
recursively, if there are changes that need to be synced. For all synced resources the meta data is pulled automatically 
(see below). If synced resources are configured as export points or contained in folders configured as export points, 
the resources are additionally copied to the corresponding export point target in the webapp folder.

* Sync selected Modules/Folders/Files (Alt+O, S or Ctrl+Shift+D): all files, folders (provided they are module resources)
 and/or modules selected in the project tree on the left hand side are synced with OpenCms
* Sync all open Editor Tabs (Alt+O, T): all files open in editor tabs are synced with OpenCms. That's particularly 
  useful if you are working on multiple files at once, e.g. a content type XSD and the corresponding formatter.
* Sync all Modules (Alt+O, A): Syncs all module resources of all modules to OpenCms
* Sync specific module (Alt+O, M, 1-n): Syncs all module resources of a specific module to OpenCms

### Pulling Meta Data ################################

While meta data is pulled automatically during sync operations, you can choose to pull all meta data for modules on 
demand, e.g. after some extensive changes to resource properties were done in OpenCms. You can choose to pull the meta 
data for a specific module or for all modules with the following menu options:

* Pull Meta Data for selected Modules (Alt+O, U): pulls the module and resource meta data for a specific module from 
  OpenCms
* Pull all Meta Data (Alt+O, L): pulls the module and resource meta data for all modules from OpenCms

### Generating manifest.xml files ################################

OpenCms uses `manifest.xml` files to store the meta data of modules and resources that can't be stored with the 
resource files themselves. If changes have been made to meta data (either the module configuration or resource 
properties) in OpenCms, you should pull the meta data before generating the `manifest.xml` file. `manifest.xml` files
are stored in the manifest root folder.

* Generate manifest.xml for selected Modules (Alt+O, G): generates the `manifest.xml` file for the modules selected in 
  the project tree on the left hand side. This action is only enabled if only modules are selected.
* Generate manifest.xml for all Modules (Alt+O, X): generates the `manifest.xml` files for all modules

### Packaging OpenCms module zips ################################

To deploy the modules you developed to other OpenCms instances than your local machine (e.g. staging or production 
servers), module zips are needed that can be imported into OpenCms using the Module Management found in the OpenCms 
Admin view. You can create these module zips either by exporting the modules using your local OpenCms instance or by 
using the package actions of the OpenCms plugin for IntelliJ.
Before packaging module zips the `manifest.xml` files have to be generated (see above) or refreshed if any changes were 
made after the last generation.

* Package Module Zip for selected Modules (Alt+O, Z): packages the module zip file for for the modules selected in the 
  project tree on the left hand side. This action is only enabled if only modules are selected.
* Package Module Zips for all Modules (Alt+O, I): packages the module zip files for all modules

### Importing modules ################################

After you've packaged your module you can import it to your local OpenCms instance right away without leaving IntelliJ.

* Import selected Modules (Alt+O, I): imports the module zip file for for the modules selected in the
  project tree on the left hand side. This action is only enabled if only modules are selected.
* Import all Modules (Alt+O, R): imports all modules
* Import specific module (Alt+O, T, 1-n): imports the selected module

### Publishing ################################

The OpenCms plugin for IntelliJ can start direct publish sessions in OpenCms. That's particularly useful if you want to
check your work not only on the offline site, but also on the online site.

* Publish selected Modules/Folders/Files (Alt+O, P): a direct publish session for all files, folders (provided they are 
  module resources) or modules selected in the project tree on the left hand side is triggered in OpenCms.
* Publish all open Editor Tabs (Alt+O, E): a direct publish session for all files open in editor tabs are synced to 
  OpenCms is triggered in OpenCms
* Publish all Modules (Alt+O, H): a direct publish session for all module resources of all modules is triggered in 
  OpenCms
* Publish specific module (Alt+O, B, 1-n): a direct publish session for all module resources of a specific module is 
  triggered in OpenCms


## Context menus ################################################################

In addition to the OpenCms menu in IntelliJ's Tools menu, the OpenCms plugin for IntelliJ adds some context menus. 
Each of those offers a reduced set of actions applicable to respective context. All the actions available in context 
menus are also available in the Tools menu, the context menus offer an additional access to the same functionality.


### Project Popup Menu ################################

[[/screens/6-ProjectMenu.png]]

The project popup menu can be accessed by right clicking on any file, folder or module in the project tree on the left 
hand side.

* Sync selected Modules/Folders/Files: all files, folders (provided they are module resources) and/or modules selected 
  in the project tree on the left hand side are synced with OpenCms
* Pull Meta Data for selected Modules: pulls the module and resource meta data for a specific module from OpenCms
* Publish selected Modules/Folders/Files: a direct publish session for all files, folders (provided they are module 
  resources) or modules selected in the project tree is triggered in OpenCms
* Generate manifest.xml for selected Modules: generates the `manifest.xml` file for the modules selected in the project 
  tree. This action is only enabled if only modules are selected.
* Package Module Zip for selected Modules: packages the module zip file for the modules selected in the project tree.
  This action is only enabled if only modules are selected.
* Import selected modules: imports the selected module(s) to the local OpenCms instance. The modules have to be packaged
  before.


### Editor Popup Menu ################################

[[/screens/7-EditorMenu.png]]

The editor popup menu can be accessed by right clicking in the editor.

* Sync File: syncs the file currently opened in the editor to OpenCms
* Publish File: a direct publish session for the file currently opened in the editor is triggered in OpenCms


### Editor Tab Popup Menu ################################

[[/screens/8-TabMenu.png]]

The editor tab popup menu can be accessed by right clicking on any of the editor tabs (usually above the editor).

* Sync File: syncs the file that was right clicked to OpenCms
* Sync all open Editor Tabs (Alt+O, T): all files open in editor tabs are synced with OpenCms. That's particularly useful 
  if you are working on multiple files at once, e.g. a content type XSD and the corresponding formatter.
* Publish File: a direct publish session for the file that was right clicked is triggered in OpenCms
* Publish all open Editor Tabs (Alt+O, E): a direct publish session for all files open in editor tabs are synced to 
  OpenCms is triggered in OpenCms

### OpenCms Tool Window ################################

[[/screens/9-OpenCmsToolWindow.png]]

The OpenCms tool window displays the plugin's console that is used to log the executed actions. If an error occurs 
during any plugin action, a corresponding message is displayed in the console using a bold red font.


------------------------------------------------------------------------------------------------------------------------
Next: [[Usage Hints|5 Usage Hints]]
