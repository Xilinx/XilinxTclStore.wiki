# Access During Beta Program (2013.4)
During the beta program, this is controlled by the following param:

`set_param gui.enableTclAppStore 1`

# To Open and Browse the Repository
In the menu bar, go choose *Tools->Tcl App Store*

# Installing an App
Choose your app and click on install.  The procs defined in the app are now available on subsequent Vivado sessions.  Procs are pulled to the global namespace and appear like native vivado built in commands.  Tcl commands also show up in the help infrastructure.

The following screenshot highlight the steps. It is recommended to refresh the catalog (*Refresh* button) to make sure that the last version of the app is installed.

[[/images/TclAppStoreGUI-Install.png|align=center|width=1241px|alt=Figure 1 - Install an App]]

Once the app has been installed, the list Tcl procs available from the app is reported along with a one-line summary.

[[/images/TclAppStoreGUI-ListProcs.png|align=center|width=1241px|alt=Figure 2 - Available Tcl Procs]]

# Uninstalling an App
Select the app that you have installed.  In the details section there is a hyperlink to uninstall.  Once you have uninstalled, the procs are no longer available at the Tcl command line.

[[/images/TclAppStoreGUI-Uninstall.png|align=center|width=1241px|alt=Figure 3 - Uninstall an App]]

# Refreshing the Repository
Click on the Refresh button in the App Store dialog.  This will query the git repository and refresh the app catalog to get the latest version of each app.

Refer to *Figure 1* above for the location of the *Refresh* button.

# Disabling Catalog Refresh
For some companies that are concerned about applications querying information outside their firewall, there is a feature to disable refreshing of the repository.  This prevents Vivado from querying the app catalog - and users are limited to the current static version of the repo.  To disable refresh capability, the following Tcl param can be set in the startup init.tcl script for all Vivado sessions:
'set_param tclapp.enableGitAccess 0'

#Shared or Local Repositories
Vivado supports local repositories for sharing code locally rather than through the publicly git repository.  This is used for testing and local development of new apps, as well as to share private repos that should not be accessible to the public.  Make sure this param is set prior to opening the repo browse view - and do not change this value during your Vivado session.    To point Vivado to a local repo, the following parameter can be set:
'set_param tclapp.sharedRepoPath <PATH_TO_LOCAL_REPO>'