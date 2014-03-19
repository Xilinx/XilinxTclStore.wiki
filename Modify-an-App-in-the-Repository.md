# How to Modify an existing app

The process for modifying an app is fairly similar to that of adding a new app.  The difference is that you are typically making smaller check-ins to fewer files.  Usually modifying a single file to fix a bug or adding a new proc.  

The approval process is also equivalent as adding a new app.  The pull request is sent to the Gate Keepers and the app owner (you if you are the app owner or someone else if you are just contributing to another app) will need to verify that the new code does not break the regression suite and passes the linter.

1. Clone the GitHub repo to a local repository \<WORKING_DIR\>

  On Windows
  ```bash
  cd <WORKING_DIR>
  git clone https://github.com/<USER>/XilinxTclStore.git
  cd XilinxTclStore
  git checkout master
  git remote add upstream https://<USER>@github.com/Xilinx/XilinxTclStore.git
  ```

  On Linux
  ```bash
  cd <WORKING_DIR>
  git clone https://<USER>@github.com/<USER>/XilinxTclStore.git
  cd XilinxTclStore
  git checkout master
  git remote add upstream https://<USER>@github.com/Xilinx/XilinxTclStore.git
  ```

2. Update the content of the local repository with the latest content from Xilinx Tcl Store

  The local repository must first be updated with the content from the *upstream* remote (Xilinx Tcl Store). This can be done with a 
  single *git pull* command or a combination of *git fetch* and *git merge* commands. Once the local repository has been updated, it
  can be pushed to the *origin* remote before making any change:

  ```bash
  git pull upstream master
  git push origin master
  ```

3. Add/modify the appropriate file(s)
4. Run the linter and fix any errors
5. Run the package generation flows and make sure the pkg and tcl index files are added
6. **Update the app version number**. If this version is not updated, the changes made in the app won't be pulled by other users

  Note: The package version number should have the format \<MAJOR_VERSION\>.\<MINOR_VERSION\>. The \<MINOR_VERSION\> version number needs to be incremented for every change made to the app. Otherwise Vivado will not be able to pull the changes from GitHub. The \<MAJOR_VERSION\> version number needs to be incremented *only* when the changes in the app's API are such that it is no more compatible with the previous version. Those requirements are directly driven by the handling of packages by the Tcl language.

7. If a new script is added to the app, then add a new test script to the app's regression test suite.

   if the only changes are updates in some existing script(s), then verify whether the changes should result in adding one of more test to the app's regression test suite
8. Run the regression test suite of the app and verify that none of the test have been broken
9. Commit your changes to your GitHub repo

  ```bash
  git add <files_to_include_in_the_commit>
  git commit -m '<commit message>'
  git push origin master
  ```

10. Go to github.com and issue a pull request
