# Gate Keeper Steps for Merging a Pull Request

Make sure you are set up as a normal contributor (name/email/proxy config settings)

Since you will be merging content from other branches and repos, you need to set some merge configuration options:
```bash
git config --global merge.defaultToUpstream true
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
  
