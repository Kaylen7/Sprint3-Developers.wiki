🤓 Useful git commands to work with this project. 

## Remove database from tracked 
 Run `git update-index --assume-unchanged config/database.json`. 

Now local changes made to database won't be tracked by git. Remote will keep initial `database.json`. 

## Add database to monitoring
 Run `git update-index --no-assume-unchanged config/database.json`. 

Now local changes made to database won't be tracked by git. Remote will keep initial `database.json`. 
