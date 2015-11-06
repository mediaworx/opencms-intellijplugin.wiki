## 1.6.1 (6 November 2015, bug fix release)

* Fixed IntelliJ 15 incompatibility (thanks to Hauke Hans, who did the fixing)

## 1.6 (24 November 2014, bug fix release)

* Avoid NullPointerException when the plugin's configuration is initialized for the first time
  ([[GitHub issue #1|https://github.com/mediaworx/opencms-intellijplugin/issues/1]])
* Fixed missing file separator issue when pulling modules from OpenCms for the first time
  ([[GitHub issue #2|https://github.com/mediaworx/opencms-intellijplugin/issues/2]])
* Minor improvement in configuration handling
* Integrated an updated version of the 
  [[manifest generator|https://github.com/mediaworx/opencms-manifestgenerator]] (1.5)

## 1.5 (October 2014, first public version)

* Module names are now generated using a naming scheme, so they don't have to be provided manually for each module any
  longer
* Minor UI tweaks
* Documentation on GitHub

## 1.4 (02 September 2014)

* Restored IntelliJ 11 compatibility
* Monitoring the OpenCms module configuration and refresh the plugin after changes so that reloading the project no longer is necessary
* Automatically refresh resources in the classes folder before syncing so that all current files are synced
  (after a build it might take a while until IntelliJ "realizes" that there have been changes)
* Use a placeholder instead of a real date in manifest_stub.xml to avoid merge conflicts
* Refresh the manifest root after generating manifest files so that the new files are displayed immediately
* Show an error message if the configured webapp root or the OpenCms config folder is not found
* Workaround: Don't delete the IDE Connector when deleting folder resources from export points
* Bugfix: Only publish automatically after file change events if the user did not click "Cancel"

## 1.3 (15 July 22014)

* Use placeholders in mate XML files to avoid VCS conflicts
* Improved Exception handling

## 1.2 and before

* Integration of OpenCms menus at different locations in IntelliJ
    * Main menu
    * Project popup menu
    * Editor popup menu
    * Editor tab popup menu
* Integration of an OpenCms tool window containing the plugin's console (logging all plugin actions)
* Implemented sync to and from the OpenCms VFS (single files, selected files/folders/modules, all files/folders/modules).
* Implemented configurable Sync Mode (PUSH, SYNC, PULL)
* Sync files for all resource paths configured in the OpenCms module configuration (a prior version was only able to
  sync resources under `/system/modules/[modulename]`
* ExportPoint handling
* Automatically reflect the local file operations delete/move/rename in the VFS ... but ask the user first
* Configurable Auto Publish
* Manual Publishing of files/folders/modules
* Meta data pull
* Generation of module manifests
* Packaging of module zips that can be imported in OpenCms
