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

If you are using version control, you might want to exclude the content of the classes folder, since usually compiled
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


## Limitations of the export point handling when deleting

When multiple modules have export points pointing to the same folder on the webapp's file system then there may be some
issues when deleting folders beneath the export point target that are used by both modules. 

Let's have a look at the following scenario:

* Module 1 has a folder `/system/modules/com.mycompany.module1/resources` that has an export point exporting to 
  `/my/local/webapps/opencms/resources`
* Module 2 has a folder `/system/modules/com.mycompany.module2/resources` that has an export point that is also 
  exporting to `/my/local/webapps/opencms/resources`
  
If both modules have a subfolder `javascript` beneath the `resources` folder, then the files of both modules will be 
deleted from `/my/local/webapps/opencms/resources` if the `javascript` folder is deleted in one of the modules. It's a 
rare case, but you should keep in mind that this might be an issue.

Less rare is the case that you have multiple modules that contain a classes folder that's exported to 
`WEB-INF/classes`. To avoid unwanted deletion of classes because of export point handling, everything beneath 
`WEB-INF/classes` is left untouched during export point deletion. That might lead to some obsolete class files 
scattered across your `classes` folder. If that happens, you can clean your classes folder by hand (but never delete
the path `WEB-INF/classes/com/mediaworx/opencms/ideconnector` because that's where the IDE connector is stored) and
then rebuild and resync all your modules containing classes.

We already have a solution for improved export point handling in mind, but there is no time frame as to when it will be
implemented.

## Boosting the performance with OpenCms 9.5

OpenCms introduced a new password encryption method (scrypt) that is deliberately slow to make it harder for brute-force 
attacks to succeed. While security-wise this is a good thing for public servers, it cripples CMIS performance on 
development machines. Since CMIS is stateless, the user credentials are transmitted and processed for every resource 
that is synced by the OpenCms plugin for IntelliJ. So syncing a large set of resources is much slower with OpenCms 9.5 
than it was with OpenCms 9 and before.

Fortunately it's possible to configure your local environment to use the old encryption method MD5 (we don't mind being
less secure on local development machines that aren't accessible publicly anyway). But by doing so all existing 
passwords lose their validity, because they are stored in scrypt format in the database, so you can't login afterwards. 
To get the users up and running again, you have to update the password fields in the database. 

Here's a step by step guide to configure an existing OpenCms 9.5 to use MD5 instead of scrypt for password encryption.
We don't guarantee that this will work in every scenario. I've tested it using Tomcat and PostgreSQL and it worked like
a charm, but you should make a backup before trying this.

### Configuration

Stop Tomcat (or whatever container you are using). Edit the file `[your webapp root]\WEB-INF\config\system.xml`, locate
the `passwordhandler` node, comment out scrypt related tags and add the MD5 digest-type. That's how your 
`passwordhandler` node should look like afterwards: 

    <passwordhandler class="org.opencms.security.CmsDefaultPasswordHandler">
      <encoding>UTF-8</encoding>
      <!--digest-type>scrypt</digest-type-->
      <digest-type>MD5</digest-type>
      <param name="compatibility.convert.digestencoding">false</param>
      <!--param name="scrypt.settings">16384,8,1</param-->
    </passwordhandler>

If you copy and paste this, please check the encoding you use in advance. Make sure you don't accidentally change the 
encoding by pasting the whole `passwordhandler` node.

### Database update

After switching the digest-type to MD5 you have to reset your passwords to an MD5 encrypted version.
Execute the following SQL commands in your OpenCms database to set the default passwords for the default users:

    UPDATE cms_users SET user_password = 'ISMvKXpXpadDiUoOSoAfww==' WHERE user_name='Admin';
    UPDATE cms_users SET user_password = '1B2M2Y8AsgTpgAmY7PhCfg==' WHERE user_name='Guest';
    UPDATE cms_users SET user_password = 'sK7r8wsJJNi2WnEyo1YABA==' WHERE user_name='Export';
  
And again the important hint: you should at least backup the existing user data just in case something goes wrong and 
you want to get back to scrypt.

### Test

After you've updated the database and committed the changes, restart your servlet container. Now you should be able
to login with the well known default administrator credentials (Admin / admin). Don't forget to change the password!

## Working with remote OpenCms servers

The OpenCms plugin for IntelliJ is intended to work with a local OpenCms instance. But it may as well be used with a
remote OpenCms instance as sync target, as long as you mount the webapp's file system to your local machine
(with read and write access). That way the plugin can parse the OpenCms configuration files and handle export points as
if OpenCms would be running locally.

Keep in mind that this may be noticeably slower than working on your local machine.
