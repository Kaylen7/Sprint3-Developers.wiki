🤓 Useful git commands to work with this project. 

## Remove database from stage index
1. Add `config/database.json` to `.gitignore`. 
2. Run `git rm --cached config/database.json`. 
3. `git add` changes and commit them `git commit -m ""`. 
4. Push changes in branch to remote repo.

Now local changes made to database won't be tracked by git. Remote will keep initial `database.json`. 