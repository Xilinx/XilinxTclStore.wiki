# Accessing Xilinx Tcl Store During Beta Program (2013.4)
During the beta program, the Xilinx Tcl Store is controlled by the following param (2013.4 ONLY):

`set_param gui.enableTclAppStore 1`

# Opening and Browsing the App Repository
In the menu bar, go choose *Tools->Xilinx Tcl Store*

# Installing an App
Choose your app and click on install.  The procs defined in the app are now available on subsequent Vivado sessions.  Procs are pulled to the global namespace and appear like native vivado built in commands.  Tcl commands also show up in the help infrastructure.

The following screenshot highlight the steps. It is recommended to refresh the catalog (*Refresh* button) to make sure that the last version of the app is installed.

[[/images/TclAppStoreGUI-Install2.png|align=center|width=1241px|alt=Figure 1 - Install an App]]

Once the app has been installed, the list Tcl procs available from the app is reported along with a one-line summary.

[[/images/TclAppStoreGUI-ListProcs2.png|align=center|width=1241px|alt=Figure 2 - Available Tcl Procs]]

# Getting Help from an Installed App

Once an app has been installed, the proc names change as an hyperlink. Clicking on any proc name opens a context window with a *Help* menu item. Selecting *Help* opens an embedded help information for the selected proc.

[[/images/TclAppStoreGUI-ProcHelp.png|align=center|width=1241px|alt=Figure 3 - Getting Help from a Proc]]

# Accessing the Tcl procs from an Installed App

Once an app has been installed, all the procs that belong to this app can be accessed in two different ways:

1. From the *::xilinx::myapp* namespace. When Vivado starts, an entry point (a wrapper) is automatically created for all the procs of all the installed apps under the *::xilinx::myapp* namespace.
2. From the app namespace *::tclapp::mycompany::myapp* where the proc has been defined.

For example, once *designutils* has been installed, the proc *report_parts* can be accessed as illustrated below:

```tcl
vivado> ::xilinx::designutils::report_parts
vivado> ::tclapp::xilinx::designutils::report_parts
```

The advantage of calling the proc from the *::xilinx* namespace is that the wrapper that is automatically created supports number of default command line arguments such as -help, -verbose and -quiet

```tcl
vivado> ::xilinx::designutils::report_parts -help
xilinx::designutils::report_parts

Description: 
(User-written application)
report all the available parts that match a pattern


Syntax: 
xilinx::designutils::report_parts  [-quiet] [-verbose] [<pattern>]

Returns: 
0


Usage: 
  Name         Description
  ------------------------
  [-quiet]     Ignore command errors
  [-verbose]   Suspend message limits during command execution
  [<pattern>]  Pattern for part names
               Default: *

Categories: 
xilinxtclstore, designutils, user-written
```

# Updating an App
If after refreshing the catalog a new version of an app is available, the app can be automatically updated by pusing the *Update* button. A warning icon on the app is showing that a new version is available.

[[/images/TclAppStoreGUI-Update2.png|align=center|width=1020px|alt=Figure 4 - Update an App]]

# Uninstalling an App
Select the app that you have installed.  In the details section there is a hyperlink to uninstall.  Once you have uninstalled, the procs are no longer available at the Tcl command line.

[[/images/TclAppStoreGUI-Uninstall2.png|align=center|width=1241px|alt=Figure 5 - Uninstall an App]]

# Refreshing the Repository
Click on the Refresh button in the Xilinx Tcl Store dialog.  This will query the git repository and refresh the app catalog to get the latest version of each app.

Refer to *Figure 1* above for the location of the *Refresh* button.

# Disabling Catalog Refresh
For some companies that are concerned about applications querying information outside their firewall, there is a feature to disable refreshing of the repository.  This prevents Vivado from querying the app catalog - and users are limited to the current static version of the repo.  To disable refresh capability, the following Tcl param can be set in the startup init.tcl script for all Vivado sessions:

`set_param tclapp.enableGitAccess 0`

[[/images/TclAppStoreGUI-GitDisabled2.png|align=center|width=1241px|alt=Figure 6 - GIT Access Disabled]]

#Shared or Local Repositories
Vivado supports local repositories for sharing code locally rather than through the publicly git repository.  This is used for testing and local development of new apps, as well as to share private repos that should not be accessible to the public.  Make sure this param is set prior to opening the repo browse view - and do not change this value during your Vivado session.    To point Vivado to a local repo, the following parameter can be set:

`set_param tclapp.sharedRepoPath <PATH_TO_LOCAL_REPO>`

**Note: This parameter is not available with Vivado 2013.4**