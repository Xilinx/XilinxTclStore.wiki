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
  cd cd XilinxTclStore
  ```

3. Merge the pull request. This step is based on the pull request number that is unique and incremental for each pull request.
  ```bash
  git pull origin refs/pull/<pull_request_number>/head
  For example, if the pull request number is 173:
  git pull origin refs/pull/173/head
  ```

4. Verify that there was no merge conflict. Any conflict must be resolve before proceeding.

5. Now that the code from the pull request has been merge, it must be tested:

  - The Vivado linter must be run on the modified scripts
  - The app(s) test suite(s) must be run

6. Start Vivado from a different directory and point to the temporary directory where the Xilinx repo has been checked out and the pull request merged
  ```bash
  setenv XILINX_TCLAPP_REPO <ABSOLUTE_PATH_TO_TEMPORARY_DIRECTORY>/XilinxTclStore
  vivado -nojournal -nolog
  ```

7. Run Vivado linter on the app
  ```bash
  vivado% lint_files [glob <ABSOLUTE_PATH_TO_TEMPORARY_DIRECTORY>/XilinxTclStore/tclapp/mycompany/myapp/*.tcl]
  ```

8- Source all the scripts under the app just to make sure that they don't contain some errors that would prevent the app from installing
  ```bash
  vivado% foreach file [glob <ABSOLUTE_PATH_TO_TEMPORARY_DIRECTORY>/XilinxTclStore/tclapp/mycompany/myapp/*.tcl] { source -notrace $file }
  ```

9- Run the test suite under Linux
  ```bash
  vivado% source <ABSOLUTE_PATH_TO_TEMPORARY_DIRECTORY>/XilinxTclStore/tclapp/mycompany/myapp/test/test.tcl
  ```

10- Remove temporary directory for cleanup

11- If no issue has been discovered in the pull request, go to GitHub and add a comment to the Gate Keeper that the merge can be performed. If there was any issue with the code inside the pull request, the pull request must be rejected with a comment explaining the issue. It is then up to the contributor to fix the issue(s) and re-submit a pull request once the issue(s) have been fixed.
