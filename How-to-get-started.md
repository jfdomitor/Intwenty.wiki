
## To get started

There are two ways to start with Intwenty. Using the Nuget package or forking the github repository. The easiest way is to fork the github repo, and start working in Visual Studio 2019 or later. 

If you choose to use the Nuget package, you have to:
- Include client dependencies
- Set up navigation to the Intwenty administrative endpoints / views
- Configure your application startup <https://github.com/Domitor/Intwenty/wiki/Application-startup>


1. Fork the repository.
2. Open and debug the solution (IntwentyDemo.sln), it will use SQLite as default database.
3. Go to [System Administration/Validate Meta Model], to check that the example model is up and running.
4. Go to [System Administration/Configure Database], to create database objects according to the meta model.
5. Go to [System Administration/Run System Tests], to run a self test.
6. The system should now be up and running.

## And then what ?
1. Explore the System Administration Menu, which is where you create applications and maintain your model.

2. Use [System Administration/Manage Applications] and try to create a new application.

3. Don't forget to use [System Administration/Validate Meta Model] and [System Administration/Configure Database] after changes to the model.


