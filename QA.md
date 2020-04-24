# Questions & Answers
#### Can I use Intwenty just as a data provider ?
Yes you can. Intwenty can be used as a helper in any part of the application. If you prefer to develop your own UI and API:s, it's possible to just use the IntwentyDataService to manage data.

#### What about security in Intwenty ?
Intwenty implements asp.net core Identity, so there's no requirement to use Entity Framework.

Add the following to your StartUp.cs to use Identity with Intwenty.

             services.AddDefaultIdentity<IntwentyUser>()
             .AddRoles<IntwentyRole>()
             .AddUserStore<IntwentyUserStore>()
             .AddRoleStore<IntwentyRoleStore>();