# How to Modify an existing app

The process for modifying an app is fairly similar to that of adding a new app.  The difference is that you are typically making smaller check-ins to fewer files.  Usually modifying a single file to fix a bug or adding a new proc.  

The approval process is also equivalent as adding a new app.  The pull request is sent to the Gate Keepers and the app owner (you if you are the app owner or someone else if you are just contributing to another app) will need to verify that the new code does not break the regression suite and passes the linter.

1. clone the repo to a local repository
2. add/modify the appropriate file(s)
3. run the linter and fix any errors
4. run the package generation flows and make sure the pkg and tcl index files are added
5. commit your changes to your GitHub repo
6. go to github.com and issue a pull request
