# Running the app stack  
At this time we are still developing and they are treated as separated entities.  
We have plans to make them run together when the product is finished.  
Below are separated instructions for Backend and Frontend.  

### Frontend: How to start   
🚧 the guide doesn't exist yet.  

### Backend: How to start  

Make sure you have mysql server running. Install the database from `sql/sote-kasvu.sql`, then run all other queries in the .sql-files in that directory. Once we're ready for production everything will be moved to a single sql file.

Create an `.env` file, using `.env-example` as an example. You'll need the database login credentials for your newly created database. It might be a good idea to create a new user in mysql just for this app with no privileges outside of this database.

You'll also need to configure a mail server for outgoing mail. `Mailtrap.io` is free and good for development, but for production you'll need a real server.

Run `npm install` in the root directory of the project to install all dependencies. `npm run devStart` runs the app with nodemon. A production script will be created later when we're staging this to production.