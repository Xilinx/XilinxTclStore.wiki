# Work Flow between the Contributor, the App Owner and the Gate Keeper

1. The Contributor clones his GitHub repo in a local area (Windows or Linux)

2. The Contributor add or modify some code and commit the changes to his/her GitHub repo

3. The Contributor goes to GitHub.com and submit a *pull request*

4. The Gate Keeper receives the *pull request*. He adds a comment to it and assign the *pull request* to the App Owner

5. The App Owner gets notified. He has the responsability to check the code inside the pull request (linter and regression test suite)

6. If the code is passing the tests, the App Owner adds a comment to the *pull request* from GitHub.com
  
   If the code is failing the tests, the App Owner adds some explainations to the *pull request* from GitHub.com and rejects the *pull request*
   
7. Once the App Owner has blessed the *pull request*, the Gate Keeper merges the code inside the Xilinx repo, adds a comment and close the *pull request*

