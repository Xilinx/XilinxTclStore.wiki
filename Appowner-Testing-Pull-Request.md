# App Owner Steps for Testing a Pull Request

Make sure you are set up as a normal contributor (name/email/proxy config settings)

To prevent corruption of your working area, it is recommended to perform the following steps inside an empty directory. The directory can be deleted once the pull request has been tested.

1. Create a repository by cloning XilinxTclStore into a temporary directory.
  ```bash
  On Windows
  git clone https://github.com/Xilinx/XilinxTclStore.git
  On Linux
  git clone https://<USER>@github.com/Xilinx/XilinxTclStore.git
  ```

2. Enter the repository that has been just checked out
  ```bash
  cd XilinxTclStore
  ```

3. Merge the pull request. This step is based on the pull request number that is unique and incremental for each pull request.
  ```bash
  git pull origin refs/pull/<pull_request_number>/head
  ```
  For example, if the pull request number is 173:
  ```bash
  git pull origin refs/pull/173/head
  ```

4. Verify that there was no merge conflict. Any conflict must be resolve before proceeding.

5. Now that the code from the pull request has been merged, it must be tested:
  - The Vivado linter must be run on the app scripts
  - The app test suite must be run to verify that the code does not break the regression tests

6. Start Vivado from a different directory and point to the temporary directory where the Xilinx repo has been checked out and the pull request merged:
  ```bash
  shell% setenv XILINX_TCLAPP_REPO <ABSOLUTE_PATH_TO_TEMPORARY_DIRECTORY>/XilinxTclStore
  shell% vivado -nojournal -nolog
  ```
  Or set the parameter *tclapp.sharedRepoPath* inside Vivado:
  ```bash
  shell% vivado -nojournal -nolog
  vivado% set_param tclapp.sharedRepoPath <WORKING_DIR>/XilinxTclStore
  ```

7. If the app is not already loaded, it can be loaded (i.e installed) from the command line with the ::tclapp::load_app command

  Make sure that GIT Access is turned off. Otherwise the Tcl App Store will not use the catalog from the local XilinxTclStore repository
  ```tcl
  set_param tclapp.enableGitAccess 0 
  ```
  If the app is already loaded, you will need to unload the app before. The list of loaded apps can be reported with the ::tclapp::list_apps command:
  ```tcl
  ::tclapp::list_apps
  ::tclapp::unload_app <COMPANY>::<APP>
  For example:
  ::tclapp::unload_app xilinx::designutils
  ```
  Use the ::tclapp::load_app command to load you app:
  ```tcl
  ::tclapp::load_app -namespace <COMPANY>::<APP> <COMPANY>::<APP>
  For example:
  ::tclapp::load_app -namespace {xilinx::designutils} xilinx::designutils
  ```
  Note: the app can also be uninstalled/installed from the GUI.

8. Verify that all the expected procs are visible and accessible under the \<COMPANY\>::\<APP\> namespace

  If some procs are missing, it is most likely because they have not been exported inside the Tcl script where they have been defined.

  The command line arguments should also be tested through the help system:

  ```tcl
  <COMPANY>::<APP>::<PROC> -help
  For example:
  xilinx::designutils::write_template -help
  ```

  The list of arguments should be verified as well as the description and return value of each procedure.

9. Open the GUI and check the list of procs displayed under the app. If some of the exported procs are missing, this is most likely due to the catalog XML that has not been rebuilt.

10. Run Vivado linter on the app
  ```bash
  vivado% lint_files [glob <ABSOLUTE_PATH_TO_TEMPORARY_DIRECTORY>/XilinxTclStore/tclapp/mycompany/myapp/*.tcl]
  ```

11. Source all the scripts under the app just to make sure that they don't contain some errors that would prevent the app from installing
  ```bash
  vivado% foreach file [glob <ABSOLUTE_PATH_TO_TEMPORARY_DIRECTORY>/XilinxTclStore/tclapp/mycompany/myapp/*.tcl] { source -notrace $file }
  ```

12. Run the app test suite
  ```bash
  vivado% source <ABSOLUTE_PATH_TO_TEMPORARY_DIRECTORY>/XilinxTclStore/tclapp/mycompany/myapp/test/test.tcl
  ```

13. Remove the temporary directory where the Xilinx repo has been checked out

14. If no issue has been discovered in the pull request during the tests, go to GitHub and add a blessing comment to the Gate Keeper. The merge can only be done once the app owner gives his/her blessing. If there was any issue with the code resulting in failure in the linter or regression test(s), the pull request must be rejected with a comment explaining the issue(s). It is then up to the contributor to fix the issue(s) and re-submit a pull request once the issue(s) have been fixed.
