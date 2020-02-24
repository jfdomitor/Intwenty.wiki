The meta model is constructed by a few classes used to describes different kind of objects, such as database objects or GUI components. Three properties is common for all classes
- MetaType = Describes what kind of meta object this is.
- MetaCode = Identifies one meta object, unique within an application
- ParentMetaCode = Can be either ROOT if the object is on the application level or pointing to another MetaCode if the meta object is a child of anoter object.

## ApplicationDescription
- Used to describe applications
- Example
`new ApplicationDescription() { Id = 1, Description = "An app for managing customers", MetaCode = "CUSTOMER", Title "Customer", DbName = "Customer" }`

## MetaDataItem
- Used to describe database tables and columns used in one application
`new MetaDataItem() { AppMetaCode = "CUSTOMER", MetaType = "DATAVALUE", MetaCode = "CUSTOMERID", DbName = "CustomerId", ParentMetaCode = "ROOT",   DataType = "STRING", Mandatory = true }`