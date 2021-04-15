The service's DB scheme consists of two tables: **REPORT** and **REPORT_REQUEST**

![db scheme](https://user-images.githubusercontent.com/80893378/114836419-4e2e7c00-9ddb-11eb-9b69-386ba6902b39.png)

The **REPORT** table is intended to store report templates. Each row contains info about report template name and the report template file in binary format.

The **REPORT_REQUEST** table is intended to store sql queries that corresponds to report template's macroses. Each report template can have 0 or many sql requests. Each row contains **SQL_REQUEST** field for a query that corresponds to the certain macros. Result of the query execution is intended to replace the macros in the document. **ID_REPORT** is a foreign key to the certian report template. **PREFIX** is a sort of name for a query that macroses will use to call the query.