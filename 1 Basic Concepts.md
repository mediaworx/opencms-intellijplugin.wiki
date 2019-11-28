## Syncing

Syncing is what the OpenCms plugin for IntelliJ is mostly about. It enables developers to work in their IDE and to get
changes synced to OpenCms without resolving to crude measures like cut & paste or file uploads in OpenCms. Syncing is 
the first function the plugin got and it is still the most used. Syncing of files, folders or whole modules can be 
triggered by menu actions or by pressing `Ctrl+Shift+D`.

To determine in what direction the sync has to be done, the local file date and the resource date in OpenCms are 
analyzed and the configured sync mode (see below) is considered.

When a resource is synced with OpenCms the following steps are taken by the plugin:

* the file is transferred either from the local file system to OpenCms or vice versa using the OpenCms CMIS interface
* export points are handled (see below) if applicable
* if meta data pull (see below) is enabled, the resource meta data is pulled from OpenCms and stored in the local file
  system
* if auto publish (see below) is enabled, a direct publish session containing the resource is triggered in OpenCms

### Sync Modes

The OpenCms plugin for IntelliJ offers three different sync modes that can be configured globally and on a per module
basis.

**PUSH** 

If the sync mode PUSH is configured, the local file system is the master. All changes done to resources in OpenCms will
be overwritten by the files from the local file system. VFS resources not existing locally will be deleted from the VFS.
Properties set on resources in the VFS however will be left untouched by sync actions. 

This setting may be right for you if you want a single point of reference. Whatever is in your file system is current 
and valid, no matter what's in the VFS.

**SYNC**

If the sync mode SYNC is configured, files are synced to and from the VFS based on the modification date. The local file
system modificaton date is compared to the resources modification date in the VFS. That way changes can be made to 
your local files and in OpenCms. 

This setting might be the right one if you are used to using the OpenCms source code editor and if you don't want to 
lose the option to still use it.

**PULL**

If the sync mode PULL is configured, the OpenCms VFS is the master. All changes made to local files are overwritten by 
the corresponding files in the VFS when syncing. Local resources that don't exist in the VFS will be deleted from the 
real file system. 

This setting might be useful if you want to have a content module. Since content almost always is edited in OpenCms, 
it's a good thing to be able to pull content changes to your local file system. That way content could be put under
version control as well.

### Auto Sync

Auto sync is triggered whenever a local module resource is renamed, moved or deleted. The user is asked if the file 
change should be reflected in the VFS.

[[/screens/AutoSyncDialog.png]]

Auto Sync is also triggered if you move files from one module to another.

### Module resource handling

Every OpenCms module uses module resources. If you create a new module in OpenCms, the default module resource 
`/system/modules/[your module name]/` is automatically configured. But in some cases you must put some of your module's 
resources somewhere else (e.g. icons for file types have to be placed in `/system/workplace/resources/filetypes`). 
That's when you configure your custom module resources.

The Opencms plugin for IntelliJ can sync module resources no matter where in the VFS they are placed. To enable this 
functionality the module configuration is parsed and all module resources are extracted.

### Export point handling

Export points are a feature of OpenCms. They can be used to export specific VFS resources (files or folders) to the 
webapp's real file system. Usually export points are written during publishing, but the OpenCms module handles export 
points differently. As soon as a resource is synced that represents an export point or is contained in a folder that is
an export point, the resource is copied to the export point target. That way it's not necessary to publish for the files
to be refreshed in the webapp's filesystem.

## Publishing

The OpenCms plugin for IntelliJ enables publishing of VFS resources from right within IntelliJ. This can save lots of
roundtrips to the OpenCms workplace interface in your browser.

### Auto Publish

The OpenCms plugin for IntelliJ supports auto publishing of synced resources. With the default auto publish setting 
"FILECHANGE" in place, only the file changes that are auto synced (rename, move and delete, see above) are published 
automatically. But if you always want to check your work in the online project as well, you might consider turning on
the auto publish mode "ALL" in your project's configuration.

## Meta data pull

The OpenCms VFS keeps some meta data on resources that can't be adequately represented in the real file system (e.g. 
resource IDs, resource properties, access rights). That's why the OpenCms plugin for IntelliJ keeps an extra folder
structure to store the meta data that is being pulled during sync actions.
 
All resource meta data is stored in the Manifest Root (see 
[[Configuration - Manifest Root|3 Configuration#manifest-root]]) as separate XML files. Meta data for files is stored 
in files named `[filename].ocmsfile.xml`, meta data for folders is stored in files named `[foldername].ocmsfolder.xml`. 
The folder structure under the manifest root reflects the folder structure of the VFS.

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
	
In addition to resource meta data, module meta data is pulled as well. The module meta data is stored in a file 
called `manifest_stub.xml`. Here's how such a file might look:

	<export>
		<info>
			<creator>Admin</creator>
			<opencms_version>8.5.1</opencms_version>
			<createdate>Fri, 17 Jan 2014 15:35:11 GMT</createdate>
			<infoproject>Offline</infoproject>
			<export_version>7</export_version>
		</info>
		<module>
			<name>com.mycompany.mypackage.mymodule1</name>
			<nicename><![CDATA[My Module 1]]></nicename>
			<class/>
			<description/>
			<version>0.4</version>
			<authorname><![CDATA[My Name]]></authorname>
			<authoremail><![CDATA[my_mail@some-host.org]]></authoremail>
			<datecreated/>
			<userinstalled/>
			<dateinstalled/>
			<dependencies/>
			<exportpoints>
				<exportpoint uri="/system/modules/com.mycompany.mypackage.mymodule1/classes/" destination="WEB-INF/classes/"/>
			</exportpoints>
			<resources>
				<resource uri="/system/modules/com.mycompany.mypackage.mymodule1/"/>
			</resources>
			<parameters/>
		</module>
		<files/>
	</export>

Since meta data is pulled to the local file system, it can (and should) be placed under version control along with your
other resources.

The manifest stub and the single resource meta data files are used during manifest generation (see below).

### Meta variables

Meta data can be quite annoying when your files are under version control and multiple developers are working on the
same modules. Each sync of a resource results in a changed meta data file as well because dates have changed. And if
new files are pulled from version control and are synced to OpenCms, new UUIDs are generated for that file, which
might lead to merge conflicts as well (but those can be avoided, see below).

#### Dates

Since exact dates usually aren't relevant for version control (or for anything for that matter), you have the
option to replace those values with placeholders, so merge conflicts are avoided. The placeholders will later be 
replaced with the last file change date of the corresponding file in your local VFS folder when generating module
manifests.

You can enable this functionality by checking the option "Replace dates (created, modified) with placeholders when
pulling meta data".

Example for a meta data file with replaced dates:

	<fileinfo>
		<file>
			<source>${source}</source>
			<destination>${destination}</destination>
			<type>plain</type>
			<uuidstructure>e8a52f87-dba3-11e5-8691-b8e85636374a</uuidstructure>
			<uuidresource>e8a52f88-dba3-11e5-8691-b8e85636374a</uuidresource>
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

#### UUIDs

In an earlier version of the OpenCms Plugin for IntelliJ (until 1.7) replacing meta variables always meant replacing
dates and UUIDs at the same time. But working on real life projects we realized that generating new UUIDs with each
deployment is a bad idea. Even if OpenCms most of the time references resources by their VFS path (or at least is able
to find the right resource as long as the VFS path is right), sometimes resources are referenced by their UUID alone.
And if that UUID changes, OpenCms won't find that referenced resource and won't work as expected any longer.

With version 1.7 the option to replace UUIDs and dates was split into two options and we strongly recommend **not** to
use the option "Replace UUIDs (structure, resource) with placeholders when pulling meta data". It might be removed in
a future version of the plugin. If you want to avoid merge conflicts because of changed UUIDs, see our
[[Usage Hints|5 Usage Hints#avoiding-meta-data-merge-conflicts]].

## Manifest generation

The OpenCms plugin for IntelliJ lets you generate `manifest.xml` files that can be used to package OpenCms module zips
from within the plugin (see below) or by using Maven (or any other build tool of your choice). The generated 
`manifest.xml` file is placed in the module's manifest root.

If meta variables are used (see above), the placeholder variables are replaced during manifest generation.

## Module packaging

The OpenCms plugin for IntelliJ lets you package your finished modules into module zips that can then be imported into 
any OpenCms instance. That way you you can easily deploy your work to multiple test and production machines.
Make sure you generate the manifest before packaging a module (see above).

Packaged module zips are stored in the module's target folders as configured in the plugin configuration, see
[[Configuration - Module Zip Target Folder|3 Configuration#module-zip-target-folder]].

## Module import

With version 1.9 of the plugin new actions to import modules in OpenCms right from IntelliJ were added. You can either
select the modules to import from the OpenCms menu in the Tools menu, or you can select and right click modules in the
project tree to trigger an import. Only packaged modules in the module target folder will be imported, so make sure you
generate the manifest and package the module before importing (see above). If multiple modules are present in the target
folder, only the newest one is imported (this is determined by file date, not by version number).



------------------------------------------------------------------------------------------------------------------------
Next: [[Installation|2 Installation]]
