# Introdution.
This article will be consist of two sections:

   1. Creation of simplest plugin application.
   2. Adding a set of views to the application.

In first section we will create minimal Eclipse RCP Application, study the main configuration files and extensions, which need for such application and run the resulting app.

In second section we add 5 views to our application and study how to properly arrange them. 

As a result, our application will look like this:
![](https://github.com/elarina/Forex-Game/blob/master/icons/sceleton2.JPG)


# 1. Creation of simplest plugin application.

Eclipse for RCP and RAP Developers Version: Mars.2 Release (4.5.2) is used for writing this article.

## Install Eclipse Plug-in Development Environment.
If you use an Eclipse IDE other than Eclipse for RCP and RAP Developers, you need to install Eclipse Plug-in Development Environment at first. Otherwise you may skip this item.

Choose Help -> Install New Software.
In the appeared window choose site with updates: Mars - http://download.eclipse.org/releases/mars. 
If there is no such site, then click Add and add this address manually.

Find Eclipse Plug-in Development Environment in the list of available updates and choose it.
Click Next->Next, accept the license agreement and click Finish.
After installation restart the Eclipse.

## Creating a minimal Eclipse RCP application.
1. Choose File -> New -> Plug-in Project. New Plugin Project wizard will be opened.
2. Enter a project name 'RCP Application' and click Next.
3. Make sure 'Generate an Activator, a Java class that controls the plug-in's lifecycle' is checked.
4. Check 'This plug-in will make contributions to the UI'.
5. Make sure 'Would you like to create a rich client application' is set to Yes. Click Next.
6. Select 'RCP 3.x application (minimal)' and click Next.
7. Set 'Application window title' to 'RCP Application' and click Finish.


# 2. Adding a set of views to the application.

