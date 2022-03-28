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

The IDE Connector is an OpenCms module that must be installed on your local instance. Because of a breaking change in
OenCms 11 there are two versions of the module. Here's how it can be installed:

* Download the IDE connector module 
  [[https://github.com/mediaworx/opencms-ideconnector/raw/master/com.mediaworx.opencms.ideconnector_2.2.1.zip]] (for 
  OpenCms 11 and above) or   
  [[https://github.com/mediaworx/opencms-ideconnector/raw/ocms-10.5-compatibility/com.mediaworx.opencms.ideconnector105_2.2.1.zip]] (for 
  OpenCms 10.5 and below) to your local hard drive
* Login to OpenCms with admin rights
* Switch to the administration view
* Click on "Module Management"
* Click on "Import module with HTTP"
* Select the module zip from your local file system
* Click on "OK"
* Monitor the console output, wait for "... the module has been imported"
* Click on "OK"
* If you are using OpenCms 10.5 (or above), see below
* Restart your servlet container

## Servlet Filter Configuration in OpenCms 10.5 and above

Since OpenCms 10.5 a new ServletFilter (OpenCmsUrlServletFilter) is in use that intercepts all requests, so the CMIS 
interface that's integrated in OpenCms (Servlet cmisatom) and the IDE Connector don't work out of the box. To get both 
servlets to work, exclusions have to be configured.
Edit your web.xml, so that the filter configuration looks like this:

	<filter>
		<filter-name>OpenCmsUrlServletFilter</filter-name>
		<filter-class>org.opencms.main.OpenCmsUrlServletFilter</filter-class>
		<!-- Use the init-param to prevent rewriting for URI that start with the provided prefixes
		<init-param>
			<param-name>additionalExcludePrefixes</param-name>
			<param-value>/my-servlet-1|/my-servlet-2</param-value>
		</init-param>
		 -->
		<init-param>
			<param-name>additionalExcludePrefixes</param-name>
			<param-value>/cmisatom|/ideConnector</param-value>
		</init-param>
	</filter>


------------------------------------------------------------------------------------------------------------------------
Next: [[Configuration|3 Configuration]]
