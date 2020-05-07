# Set up Intwenty against LiteDb

- Locate your appSetting.json file, or create one
- Make sure you have a litedb folder in your wwwroot
- Set IntwentySettings.DefaultConnectionDBMS to "LiteDb", and the IntwentySettings.DefaultConnection to "Filename=wwwroot/litedb/IntwentyDb.db"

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


