The meta model is built up from a few classes used to describes different kind of objects, such as database objects or GUI components. Three properties is common for all classes
- MetaType = Describes what kind of meta object this is.
- MetaCode = Identifies one meta object, unique within an application
- ParentMetaCode = Can be either ROOT if the object is on the application level or pointing to another MetaCode if the meta object is a child of anoter object.

## ApplicationDescription
- Used to describe applications
- Example
`new ApplicationDescription() { Id = 1, Description = "An app for managing customers", MetaCode = "CUSTOMER", Title "Customer", DbName = "Customer" }`

***

## MetaDataItem
- Used to describe database tables and columns used in one application
- Example
`new MetaDataItem() { AppMetaCode = "CUSTOMER", MetaType = "DATAVALUE", MetaCode = "CUSTOMERID", DbName = "CustomerId", ParentMetaCode = "ROOT",   DataType = "STRING", Mandatory = true }`

**Valid MetaTypes** 
- DATAVALUE
- DATAVALUETABLE

**Valid DataTypes**
- STRING
- TEXT
- INTEGER
- BOOLEAN
- 1DECIMAL
- 2DECIMAL
- 3DECIMAL

Note: DATAVALUETABLE is used for applications with sub tables, for example in the `Order, Order Line pattern`, where the Order Line table should be defined as a sub table. There's no need to define the Order table as a DATAVALUETABLE since one main table is always created for every application.

***
## Meta UI Item
- Used to describe UI in applications
- Example: Create a textbox in the Customer application
`context.Set<MetaUIItem>().Add(new MetaUIItem() { AppMetaCode = "CUSTOMER", MetaType = "TEXTBOX", MetaCode = "TB_CUSTID", DataMetaCode = "CUSTOMERID", Title = "Customer ID", ParentMetaCode = "CUSTPNL1", RowOrder = 1, ColumnOrder = 1  });`

**Valid MetaTypes**
- PANEL
- TEXTBOX
- NUMBOX
- TEXTAREA
- COMBOBOX
- DATEPICKER
- CHECKBOX
- LOOKUP

Note the attribute DataMetaCode which connects the UI component to a MetaDataItem

