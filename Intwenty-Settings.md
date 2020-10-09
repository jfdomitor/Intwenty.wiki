# System Settings
Intwenty uses the appsetting.json file to enable / disable functions

```
{
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": ""
  },
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "IntwentySettings": {
    "AllowedAccounts": "All", //Are we going to accept external logins (facebook, google) or just local account creation
    "SiteTitle": "Intwenty Demo", //The name of the site
    "AuthenticatorTitle": "Intwenty Demo", //The name to use in twofactor authenitcation apps
    "DefaultConnection": "Data Source=wwwroot/sqlite/IntwentyDb.db", //Database connectionstring
    "DefaultConnectionDBMS": "SQLite", //Database = MSSqlServer | MySql | MariaDB | PostgreSQL | SQLite
    "ReCreateDatabaseOnStartup": true, //For developing (create tables if they not exist)
    "SeedDatabaseOnStartUp": true, //For developing (control seeding static data on startup)
    "UseDemoSettings": true, //Create demo accounts
    "DemoAdminUser": "admin@intwenty.dev",
    "DemoAdminPassword": "password",
    "DemoUser": "user@intwenty.dev",
    "DemoUserPassword": "password",
    "NewUserRoles": "", //Assign new users these comma separated roles
    "EnableUserGroups": true, //Enable user groups
    "LocalizationMethod": "UserLocalization", // SiteLocalization | UserLocalization
    "DefaultCulture": "en-US", //en-US, sv-SE
    "EnableTwoFactorAuthentication": true,
    "ForceTwoFactorAuthentication": false,
    "EnableEMailVerification": true,
    "EnableAPIKeyGeneration": true,
    "MailServiceServer": "",
    "MailServicePort": 25,
    "MailServiceUser": "",
    "MailServicePwd": "",
    "MailServiceFromEmail": "",
    "RedirectAllOutgoingMailTo": "",
    "SystemAdminEmail": "",
    "UserAdminEmail": "",
    "SupportedLanguages": [
      {

        "Name": "English",
        "Culture": "en-US"
      },
      {
        "Name": "Swedish",
        "Culture": "sv-SE"
      }
    ]

  }
}

/*
SQLSERVER: "Data Source=localhost;Initial Catalog=IntwentyDB;User ID=sa;Password=your_password;MultipleActiveResultSets=true"
MARIADB: "Server=127.0.0.1;Database=IntwentyDb;uid=root;Password=your_password"
MARIADB: "Server=db4free.net;Database=intwentydb;uid=intwenty_user;Password=your_password"
POSTGRES: "Server=127.0.0.1;Port=5432;Database=IntwentyDb;User Id=postgres;Password=xxxxxxx;"
SQLITE: "Data Source=wwwroot/sqlite/IntwentyDb.db"
*/
```





