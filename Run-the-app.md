# Running the app stack  
At this time we are still developing and they are treated as separated entities.  
We have plans to make them run together when the product is finished.  
Below are separated instructions for Backend and Frontend.  

### Frontend: How to start   
Open up `packages.json`file and then check the line 4 where reads "proxy", add there your backend ip address + port. Why this? So frontend can mimic that it runs "backend" stuff locally from same address as the frontend is.

Run following command to install all dependencies to be needed for this project in root directory of frontend project: `npm install`.   
  
To **start** the `Create-react-app` stack in **development mode**, you have to run: `npm start`.  
To **build** the `Create-react-app` stack ready for **production**, you should run following command: `npm build`. ([Read more about deployment](https://facebook.github.io/create-react-app/docs/deployment))


### Backend: How to start  

Make sure you have mysql server running. Install the database from `sql/sote-kasvu.sql`, then run all other queries in the .sql-files in that directory. Once we're ready for production everything will be moved to a single sql file.

Create an `.env` file, using `.env-example` as an example. You'll need the database login credentials for your newly created database. It might be a good idea to create a new user in mysql just for this app with no privileges outside of this database.

You'll also need to configure a mail server for outgoing mail. `Mailtrap.io` is free and good for development, but for production you'll need a real server.

Run `npm install` in the root directory of the project to install all dependencies. `npm run devStart` runs the app with nodemon. A production script will be created later when we're staging this to production.