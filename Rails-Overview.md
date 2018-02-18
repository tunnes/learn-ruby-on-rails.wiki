**Rails Overview**  
The Rails is an frame-work provided by rails gem, it's works with a set of folders, to use this gem is just run in command line `rails new <app-name>`, but we have some parameters to help us with other this see:

`rails new <app-name>` :: Create an rails app.  
`rails __<rails-gem-version>__ new  <app-name>` :: Create an rails app with specific version.  
`rails new <app-name> --database=<database-name>` :: Create an rails app with specific database.   
`rails new <app-name> -B` :: Skip the `bundle install` command.   
`rails <app-name> server` :: Start rails app.   
`rails <app-name> server -p $PORT -b $IP` :: Start rails app with specific IP and PORT.

When we start an new rails project its create varios folders in general the most important folder is:  
````text
  |rails-app
  |-- app (The app with assets, controllers, views and models)
  |-- bin (All executable scripts to init with project)
  |-- config (The app configurations file)
  |-- db (Database files)
  |-- lib (All libs create with ruby scripts)
  |-- log (All logs of app)
  |-- public (The public to app user files)
  |-- test (The specs and other files relationed with TDD)
  |-- tmp (Temporary files)
  |-- vendor (The assets third-party library)
````   

*Rails Environments*  
In rails we can use various environments, but per default in an regular rails project wen get tree environments: *Developer*, *Test* and *Production* to use server with the environment config we can set in rails server argument like this:
````shell
rails server -e PRODUCTION 
````
*Note*: The environment argument is an rails constant an this configurations is localed in `/config/environments`