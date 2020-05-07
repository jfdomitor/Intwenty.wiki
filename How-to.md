# Set up Intwenty against LiteDb

- Locate your appSetting.json file, or create one
- Make sure you have a litedb folder in your wwwroot
- Set IntwentySettings.DefaultConnectionDBMS to "LiteDb", and the IntwentySettings.DefaultConnection to "Filename=wwwroot/litedb/IntwentyDb.db"

At the moment it is not possible to use another directory for LiteDb

      {
         "AllowedHosts": "*",
         "ConnectionStrings": {
              "DefaultConnection": "NOTUSED"
         },
         "Logging": {
            "LogLevel": {
               "Default": "Warning"
             }
         },
        "IntwentySettings": {
            "DefaultConnection": "Filename=wwwroot/litedb/IntwentyDb.db",
            "IsDevelopment": true,
            "DefaultConnectionDBMS": "LiteDb", // MSSqlServer, MySql, MariaDB, PostgreSQL, SQLite, MongoDb, LiteDb
            "SiteLanguage": "en-US",
            "AllowExternalLogins": false,
            "AllowMFA": false,
            "ForceMFA": false,
            "EnableSMSMfa": false

         }
       }

# Set up Intwenty against MariaDb

- Locate your appSetting.json file, or create one
- Make sure you have a litedb folder in your wwwroot
- Set IntwentySettings.DefaultConnectionDBMS to "MariaDB", and the IntwentySettings.DefaultConnection to "Server=127.0.0.1;Database=IntwentyDb;uid=root;Password=your_password"

      {
         "AllowedHosts": "*",
         "ConnectionStrings": {
              "DefaultConnection": "NOTUSED"
         },
         "Logging": {
            "LogLevel": {
               "Default": "Warning"
             }
         },
        "IntwentySettings": {
            "DefaultConnection": "Server=127.0.0.1;Database=IntwentyDb;uid=root;Password=your_password",
            "IsDevelopment": true,
            "DefaultConnectionDBMS": "MariaDB", // MSSqlServer, MySql, MariaDB, PostgreSQL, SQLite, MongoDb, LiteDb
            "SiteLanguage": "en-US",
            "AllowExternalLogins": false,
            "AllowMFA": false,
            "ForceMFA": false,
            "EnableSMSMfa": false

         }
       }

# Set up Intwenty against MongoDb

- Locate your appSetting.json file, or create one
- Make sure you have a litedb folder in your wwwroot
- Set IntwentySettings.DefaultConnectionDBMS to "MongoDb", and the IntwentySettings.DefaultConnection to "mongodb://localhost:27017"

      {
         "AllowedHosts": "*",
         "ConnectionStrings": {
              "DefaultConnection": "NOTUSED"
         },
         "Logging": {
            "LogLevel": {
               "Default": "Warning"
             }
         },
        "IntwentySettings": {
            "DefaultConnection": "mongodb://localhost:27017",
            "IsDevelopment": true,
            "DefaultConnectionDBMS": "MongoDb", // MSSqlServer, MySql, MariaDB, PostgreSQL, SQLite, MongoDb, LiteDb
            "SiteLanguage": "en-US",
            "AllowExternalLogins": false,
            "AllowMFA": false,
            "ForceMFA": false,
            "EnableSMSMfa": false

         }
       }

# Set up Intwenty against PostgreSQL

- Locate your appSetting.json file, or create one
- Make sure you have a litedb folder in your wwwroot
- Set IntwentySettings.DefaultConnectionDBMS to "PostgreSQL", and the IntwentySettings.DefaultConnection to "Server=127.0.0.1;Port=5432;Database=IntwentyDb;User Id=postgres;Password=xxxxxxx;"

      {
         "AllowedHosts": "*",
         "ConnectionStrings": {
              "DefaultConnection": "NOTUSED"
         },
         "Logging": {
            "LogLevel": {
               "Default": "Warning"
             }
         },
        "IntwentySettings": {
            "DefaultConnection": "Server=127.0.0.1;Port=5432;Database=IntwentyDb;User Id=postgres;Password=xxxxxxx;",
            "IsDevelopment": true,
            "DefaultConnectionDBMS": "PostgreSQL", // MSSqlServer, MySql, MariaDB, PostgreSQL, SQLite, MongoDb, LiteDb
            "SiteLanguage": "en-US",
            "AllowExternalLogins": false,
            "AllowMFA": false,
            "ForceMFA": false,
            "EnableSMSMfa": false

         }
       }

# Set up Intwenty against SQLite

- Locate your appSetting.json file, or create one
- Make sure you have a litedb folder in your wwwroot
- Set IntwentySettings.DefaultConnectionDBMS to "SQLite", and the IntwentySettings.DefaultConnection to "Data Source=wwwroot/sqlite/IntwentyDb.db"

      {
         "AllowedHosts": "*",
         "ConnectionStrings": {
              "DefaultConnection": "NOTUSED"
         },
         "Logging": {
            "LogLevel": {
               "Default": "Warning"
             }
         },
        "IntwentySettings": {
            "DefaultConnection": "Data Source=wwwroot/sqlite/IntwentyDb.db",
            "IsDevelopment": true,
            "DefaultConnectionDBMS": "SQLite", // MSSqlServer, MySql, MariaDB, PostgreSQL, SQLite, MongoDb, LiteDb
            "SiteLanguage": "en-US",
            "AllowExternalLogins": false,
            "AllowMFA": false,
            "ForceMFA": false,
            "EnableSMSMfa": false

         }
       }


# Set up Intwenty against MS SQL Server

- Locate your appSetting.json file, or create one
- Make sure you have a litedb folder in your wwwroot
- Set IntwentySettings.DefaultConnectionDBMS to "MSSqlServer", and the IntwentySettings.DefaultConnection to "Data Source=localhost;Initial Catalog=IntwentyDB;User ID=sa;Password=xxxx;MultipleActiveResultSets=true"

      {
         "AllowedHosts": "*",
         "ConnectionStrings": {
              "DefaultConnection": "NOTUSED"
         },
         "Logging": {
            "LogLevel": {
               "Default": "Warning"
             }
         },
        "IntwentySettings": {
            "DefaultConnection": "Data Source=localhost;Initial Catalog=IntwentyDB;User ID=sa;Password=xxxx;MultipleActiveResultSets=true",
            "IsDevelopment": true,
            "DefaultConnectionDBMS": "MSSqlServer", // MSSqlServer, MySql, MariaDB, PostgreSQL, SQLite, MongoDb, LiteDb
            "SiteLanguage": "en-US",
            "AllowExternalLogins": false,
            "AllowMFA": false,
            "ForceMFA": false,
            "EnableSMSMfa": false

         }
       }







