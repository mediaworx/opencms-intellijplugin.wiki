## 1.15 (6 September 2024, maintenance release)

* Dependency bumps (all dependencies were lifted to the newest versions or the versions used by OpenCms 17) 
* Module configuration in JSON files (opencms-module-config.json) only, the old IntelliJ module configuration is no 
  longer supported by IntelliJ and had to be removed
* Resolved some deprecation issues (work in progress)

## 1.14 (5 September 2024, maintenance release)

* Restore compatibility with newer IntelliJ versions
* Integrates parts of the [[Pull Request #13|https://github.com/mediaworx/opencms-intellijplugin/pull/13]] 
  (thanks to Marco Schuschnig) 
* Resolves [[Issue #12|https://github.com/mediaworx/opencms-intellijplugin/issues/12]]

## 1.13 (8 May 2024, not public)

* Restore IntelliJ compatibility, abandoned work in progress

## 1.12.3 (07 July 2022, maintenance release)

* Hotfix: Restored compatibility with IntelliJ 2022.1.3 by lazy initialization of the ToolWindow 

## 1.12.2 (28 March 2022, maintenance release)

* Fixed security warnings by bumping up dependencies using GitHub's PullRequests

## 1.12.1 (15 September 2021, maintenance release)

* Fixed a compatibility warning that was caused by including dependencies in the plugin configuration (IntelliJ's
  uiDesigner classes were accidentally included)
* Cleanup of the build settings, now the plugin's size is back to normal (6.5 MB vs. 269 MB with version 1.12)
* No functional change

## 1.12 (12 August 2021, maintenance release)

* Introduced a new way to configure OpenCms modules using a json file since the old module configuration dialogs are no
  longer supported by IntelliJ (see [[Configuration|3 Configuration#opencms-module-settings-modern-version-using-configuration-files]])
* Minor bug fixes and improved error handling
* Updated dependencies because of security warnings on GitHub
* The OpenCms IDE Connector module now uses updated dependencies as well. There are still two versions of the IDE 
  Connector, one for OpenCms 11 and above (com.mediaworx.opencms.ideconnector_2.2.zip), and one for OpenCms 10.5 and 
  below (com.mediaworx.opencms.ideconnector105_2.2.zip)

## 1.11 (11 June 2019, maintenance release)

* Updated dependencies because of security warnings on GitHub
* Fixed a problem that caused that the ideConnector client stopped working (caused by a breaking change in Jackson)
* Info: Because of a breaking change in the Manifest generation in OpenCms 11 there now are two different IDE Connector 
  versions, one for OpenCms 11 and above (com.mediaworx.opencms.ideconnector_2.1.zip), and one for OpenCms 10.5 and 
  below (com.mediaworx.opencms.ideconnector105_2.1.zip), see 
  "[[Installing the IDE Connector|2 Installation#installing-the-ide-connector]]".

## 1.10 (28 November 2019, maintenance release)

* Integrated patches from Marco Schuster (thanks a lot!) resolving issues with module detection and updating the 
  Storage annotations to current IntelliJ releases
* Updated dependencies because of security warnings on GitHub
* Moved the OpenCms main menu to IntelliJ's Tools menu because of space restrictions in the main menu and because of 
  problems on Macs where the OpenCms main menu was missing altogether

## 1.9.4 (12 June 2018, bugfix/optimization release)

* If IntelliJ was stopped at a breakpoint during debugging and a plugin action connecting to OpenCms was executed, 
  IntelliJ froze and could only be brought back to life by killing the process running the OpenCms container. This 
  was changed with the 
  [[help of Kenneth Wußmann|https://github.com/mediaworx/opencms-intellijplugin/issues/8#issuecomment-396300197]], 
  who provided code to check if a debug session is active and paused. 
  
  So now instead of freezing IntelliJ displays a dialog telling the user that OpenCms plugin actions are not possible 
  as long as a debug session is paused at a breakpoint.

## 1.9.3 (22 November 2017, bugfix release)

* Fixed a severe bug that was caused by a breaking change in IntelliJ (no UI allowed during file change events, see the 
  corresponding [[IntelliJ change on GitHub|https://github.com/JetBrains/intellij-community/commit/905e2faabc568831fe6596b8a2991c96f095f255]]) 
  and that led to IntelliJ crashing when files contained in the VFS were deleted, moved or renamed in the IntelliJ 
  project (internal tickets MCMS-64, MCMS-66).
* Fixed multiple exceptions that occurred after IntelliJ introduced concurrent module initialization (previously modules 
  were initialized sequentially) because the plugin's OpenCms module initialization code was not thread safe. Now 
  OpenCms modules are initialized only after all IntelliJ modules are initialized.

## 1.9.2 (13 June 2017, bugfix release)

* Resolved some issues with exceptions occuring in recent versions of IntelliJ (late 2016, early 2017)

## 1.9.1 (11 July 2016, bugfix release)

* Restored configurability for IntelliJ 2016.1
* Minor bugfixes

Please note that the plugin's configuration dialog has been moved from „Settings > Other Settings > OpenCms Plugin“
to „Settings > Tools > OpenCms Plugin“.

## 1.9 (24 June 2016)

* Modules can now be imported/exported to/from a different SiteRoot than "/" (as requested, see
  [[GitHub issue #5|https://github.com/mediaworx/opencms-intellijplugin/issues/5]])
* Fixed a nagging bug that led to IntelliJ crashing or becoming unresponsive if the OpenCms menu was clicked during
  IntelliJ's file indexing
* Improved manifest generation uses the "real" file date instead of the meta file date as modification date
* Bugfixes
* To use this version of the plugin, please install the IDE connector 1.9 in your local OpenCms instance (see
  [[Installing the IDE connector|https://github.com/mediaworx/opencms-intellijplugin/wiki/2-Installation#installing-the-ide-connector]])

## 1.8 (6 November 2015, not public)

* Independent configuration of meta variable replacements for dates and UUIDs (as requested, see
[[GitHub issue #4|https://github.com/mediaworx/opencms-intellijplugin/issues/4]])
* Bugfixes

## 1.7 (21 July 2015, not public)

* Major rewrite of the File analysis before Sync, moved away from the IntelliJ virtual file system to the "real" file
  system. This is a first step in making the basis of the Plugin less dependent on IntelliJ with the final goal to
  have services in OpenCms and an independent client that could be used in any IDE.
* New "Import module" actions allowing to import one, some or all modules into OpenCms right from your IDE. Yet another
  step on our way to have a service / client architecture for the Plugin, since this functionality already does not
  depend on IntelliJ.
* Tweaked the main configuration UI for Mac/Linux
* Some bugfixes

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

* Use placeholders in meta XML files to avoid VCS conflicts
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
