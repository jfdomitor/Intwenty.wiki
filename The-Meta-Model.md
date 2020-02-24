## ApplicationDescription
- Used to describe applications
- Example
`new ApplicationDescription() { Id = 1, Description = "An app for managing customers", MetaCode = "CUSTOMER", Title "Customer", DbName = "Customer" }`

## MetaDataItem
- Used to describe database tables and columns
`new MetaDataItem() { AppMetaCode = "CUSTOMER", MetaType = "DATAVALUE", MetaCode = "CUSTOMERID", DbName = "CustomerId", ParentMetaCode = "ROOT",   DataType = "STRING", Mandatory = true }`