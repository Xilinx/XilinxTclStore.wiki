# How to Modify an existing app

The process for modifying an app is fairly similar to that of adding a new repo.  The difference is that you are typically making smaller check-ins to fewer files.  Usually modifying a single file to fix a bug or adding a new proc.  The major difference is that the approval process requires initiating a pull request to the Xilinx gatekeeper - and coordinating the merge with the app owner.

1. clone the repo
2. add/modify the appropriate file(s)
3. run the linter and fix any errors
4. run the package generation flows and make sure the pkg and tcl index files are added
5. commit your changes
6. go to github.com and issue a pull request