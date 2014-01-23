# Gate Keeper and App Owner Steps for Testing a Pull Request

Make sure you are set up as a normal contributor (name/email/proxy config settings)

Since you will be merging content from other branches and repos, you need to set some merge configuration options:
```bash
git config --global merge.defaultToUpstream true
```

1. Create a repository by cloning XilinxTclStore, skip to next step if repository already exists locally
  ```bash
  On Windows
  git clone https://github.com/<USER>/XilinxTclStore.git
  On Linux
  git clone https://<USER>@github.com/<USER>/XilinxTclStore.git
  ```

2. Update local repo with github master
  ```bash
  git fetch
  ```

3. Merge any changes
  ```bash
  git merge --ff
  ```

4. Set up remote to point to the Xilinx master repo if this has not been done yet.  This is required to be able to sync the local repo with the Xilinx master repo
  ```bash
  git remote add upstream https://github.com/Xilinx/XilinxTclStore.git
  ```

5. Update local repo with \<USER\> branch
  ```bash
  git fetch remote_name
  ```

6. Merge changes from \<USER\> branch.  Use "master" or the name of the branch if the user forked.
  ```bash
  git merge remote_name/remote_branch
  e.g.
  git merge upstream/master
  ```

7. Fix any merge conlicts

8. Add the changes and commit
  ```bash
  git add .
  git commit -m "update notes"
  ```

9. Run tests and check content

10. Push to github or go to step 11
  ```bash
  git push origin master
  ```
  go to Step 12

11. Go to Github.com
  Pull Request from the \<USER\>. 
  
  If everything is good, merge, add comments and close the pull request. 
  
  If something is not good, add comments so the requester can make changes. 
  
  If something is bad, add comments, reject it and close the pull request. 
  
  https://help.github.com/articles/merging-a-pull-request

12. Delete the local repository, or forked branch if you created one.
  ```bash
  git branch -r -d remote_name/remote_branch
  e.g.
  git branch -r -d raj/rajklair
  ```
  Or in browser, delete this branch after merging when prompted.

  Done!
  
